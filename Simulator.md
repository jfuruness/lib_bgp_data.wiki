# Table of Contents
* [lib\_bgp\_data](https://github.com/jfuruness/lib_bgp_data/wiki)
* [Simulations](https://github.com/jfuruness/lib_bgp_data/wiki/Simulations)
* [Short Description](#short-description)
* [Long Description](#long-description)
* [Usage](#usage)
* [Design Choices](#design-choices)
* [Table Schema](#table-schema)

# Short Description
This module simulates various attack/defend scenarios at various adoption percentages.
# Long Description
* [Table of contents](#table-of-contents)
This simulator is quite complex, so please read carefully, and reach out to me if you have any questions. I can personally walk you through the code. Note that if you do not have a firm grasp of BGP you will not understand this. I cannot recommend enough computer networking: A top down approach. It is way better of an explanation than you will get here at UConn.

In short, the simulator works as follows. The user specifies routing policies. An internet topology is generated. 

For each percent adoption of the routing policy, the following occurs:
1. That percent of ASes adopt the routing policy
2. A random victim is chosen
3. A random attacker is chosen
4. Now the internet topology remains stable for all policies we want to check. For each policy in policies:


    a. victim sends announcement throughout the internet, assuming gao rexford, using our [extrapolator tool](https://github.com/c-morris/BGPExtrapolator)


    b. attacker performs the attack. The process for doing so is defined by the user.


    c. ASes are split into three groups: Edge ASes, etc. ASes, and top 100 ASes (by AS Rank). Each of these groups is split again into two groups: Adopting ASes, non adopting Ases.


    d. Forwarding tables are output


    e. Forwarding tables are analyzed to produce data plane and control plane data summaries (as well as a few other types of data summaries) and stores it in Postgres


5. Repeat Steps 1-4 based on number of trials
6. Summarize results into a postgres table


Start in [simulator.py](https://github.com/jfuruness/lib_bgp_data/blob/master/lib_bgp_data/simulations/simulator/simulator.py). This is the start of all the code that runs everything. 

I think first it makes sense to go over the arguments of the _run function.

* percents: This is a list of percent adoptions that you want your policies to be implemented over. For example, if your policy was ROV (route origin validation. A term we did not create, goodle what this is if you need to know), and our percents were 5, 10, 100, then the internet would be simulated with 5% of the internet adopting, and then 10% of the internet adopting, and then 100% of the internet adopting. At each adoption rate there is exactly 1 attack by one attacker, although later that might change. My boss decided also that 100% adopting would have one non adopting AS (Autonomous System), and also that 0% adoption will have exactly 1 adopting AS. This is for graphing, so that when we graph only ASes that do not adopt, we will have a data point at 100% and at 0%.
* num_trials: This is the number of trials to run your simulation on. Every time an attack/defense scenario is run, there are a few random variables. 1. The ASes that are adopting. 2. The ASes that are attacking. These are chosen however many trials you choose. We usually need ~2000 to make our results statistically significant
* exr_bash: For development only. Special bash args to pass to the [extrapolator tool](https://github.com/c-morris/BGPExtrapolator) if you are trying to debug it. Good luck with that.
* exr_cls: The extrapolator simulation class that is being run. If you want to code up a new routing policy, be sure to check out [How to code a new routing policy](https://github.com/jfuruness/lib_bgp_data/wiki/How-to-Code-a-New-Routing-Policy-For-Simulations). If you want to see the extrapolator simulator wrapper, see: (https://github.com/jfuruness/lib_bgp_data/blob/master/lib_bgp_data/extrapolator/wrappers/simulation_extrapolator_wrapper/simulation_extrapolator_wrapper.py). We will get in the weeds with this later.
* seeded_trial: This is the trial you want to jump straight to. Very useful for debugging if deterministic flag is set to true. Allows the user to start right where his script may have errored out.
* deterministic: False by default. This determines whether or not you want to run the simulations deterministically. This means that if you run the simulations twice you will get the same output. Useful for bug hunting for error reproducability. Unfortunately, sets are used throughout the code which are not deterministic. That means whenever deterministic is set to true, all these sets need to be sorted to become deterministic, which makes this much slower.
* attack_types: This is a list of all the types of attacks that you want to run. We will discuss this more later, but see here for [How to add a new attack to the simulator](https://github.com/jfuruness/lib_bgp_data/wiki/How-to-Add-a-New-Attack-Type-to-the-Simulator). Note that only one attack type will be running at any given time, and that for each policy only 1 attacker is allowed.
* adopt_policies: These are the routing policies that you want ASes to adopt during these attack/defend scenarios. Note that only one routing policy will be used per scenario (along with BGP). To add your own routing policy, see [this](https://github.com/jfuruness/lib_bgp_data/wiki/How-to-Code-a-New-Routing-Policy-For-Simulations).

Note now that most of the args after this point probably do not change, almost ever.

* number_of_attackers: The number of attackers to use at once. Only 1 allowed for now.
* rounds: Some defense policies work in rounds, such as EZ BGP. Currently we allow for only 1 round at a time.
* extra_bash_args (1-5): These are extra arguments that can be passed to your extrapolator if you have a custom extrapolator.
* edge_hijack: Can edge ASes be chosen as the attacker. By default only this is true, since typically an attacker will be an edge AS (No customers or peers)
* etc_hijack: Can etc ASes be chosen as the attacker (not edge ASes and not top 100 ASes)
* top_100_ases: Can top 100 ASes be chosen as the attacker (Top 100 by AS Rank)
* redownload_base_data: If set to true, it will download as_rank, the extrapolator, and the relationship serial-2 dataset from CAIDA. You must set this to true at least once, but afterwards it probably doesn't make sense to run it using this.

Now I think it makes sense to walk you through various portions of this code. 

1. To start with, we take these parameters and validate them.
2. If True, we download base data to download the extrapolator, as_rank, and relationships (internet topology serial-2 from CAIDA)
3. We clear all prior results
4. We subdivide ASes into edge ASes, Etc ASes, and Top 100 ASes. Edge ASes = ASes with no customers or peers. Top 100 ASes: Ases that are the top 100 by AS Rank. etc ASes: Everything else
5. We figure out the data points that we want to graph. A data point has the X axis as the percent adoption (typically) and the Y axis as the hijack, success, or disconnection rate.
6. We create a multiline tqdm, essentially a giant progress bar.
7. For each trial, for each data point, get the data.

Now to over exactly how we get that data. Go ahead and jump on over to [here](https://github.com/jfuruness/lib_bgp_data/blob/master/lib_bgp_data/simulations/simulator/data_point_info/data_point.py)

1. We generate all the possible attack/defend scenarios that we want to run at this percent adoption. Each of these scenarios is called a Test and information is saved within the [Test class](https://github.com/jfuruness/lib_bgp_data/blob/master/lib_bgp_data/simulations/simulator/data_point_info/test.py). To do this we:



    a. Iterate over all possible test attributes:
    ```python
        for number_of_attackers in number_of_attackers_list:
            for extra_bash_arg_1 in extra_bash_args_1:
                for extra_bash_arg_2 in extra_bash_args_2:
                    for extra_bash_arg_3 in extra_bash_args_3:
                        for extra_bash_arg_4 in extra_bash_args_4:
                            for extra_bash_arg_5 in extra_bash_args_5:
                                # For each type of hijack
                                for attack_cls in attack_classes:
                                    # Sets adopting ases, returns hijack
                                    # We set up here so that we can compare
                                    # one attack set up across
                                    # all the different policies
                                    if set_up:
                                        atk = self.set_up_test(attack_cls,
                                                               number_of_attackers,
                                                               trial)
                                    else:
                                        atk = None
                                    # For each type of policy,
                                    # attempt to defend against that attack
                                    for pol in policies:
                                        yield Test(atk,...
    ```



    b. We first set up the test. This involves randomly selecting the attacker, victim, and adopting ASes. The attacker and victims information is saved into a table called mrt_w_metadata. The adopting ases information is saved in the edge_ases, etc_ases, and top_100_ases tables. After choosing the attacker/victim, we have our own built in RPKI logic to determine the attributes necessary for the mrt_w_metadata tables located in [roa.py](https://github.com/jfuruness/lib_bgp_data/blob/master/lib_bgp_data/simulations/simulator/attacks/roa.py) and [rpki.py](https://github.com/jfuruness/lib_bgp_data/blob/master/lib_bgp_data/simulations/simulator/attacks/roa.py). We have to implement our own logic for this because external tools are too slow for the amount of trials we want to run.



    c. After setting up the attacker, victim, and adopting ASes, we now iterate over a for loop of the policies and yield Test classes. The reason we only iterate over the policies after setting up the test is so that we can run different policies on the exact same input so that we can truly compare between them. Note that each test instance has the attack info (victim, attacker, announcements), number of attackers, policy to defend with, the percent adoption, and extra bash arguments (for development of extrapolator). p_iter is legacy code but haven't had enough unit tests or the time to remove it.

2. For each test, we check if it is deterministic and if we have selected a seeded trial. If we have, then we skip straight to that trial and run nothing else. 
3. For each test, we run the test. This takes place in [test.py](https://github.com/jfuruness/lib_bgp_data/blob/master/lib_bgp_data/simulations/simulator/data_point_info/test.py).

When we run the test, we do the folowing:
1. Set the progress bar to show correct test info
2. Change the routing policy to be the correct policy for the test
3. Run the extrapolator
4. For the number of rounds we specify, store the output of the extrapolator for that round.

Steps 3 and 4 need further elaboration.
Running of the extrapolator takes place in [simulation_extrapolator.py](https://github.com/jfuruness/lib_bgp_data/blob/master/lib_bgp_data/extrapolator/wrappers/simulation_extrapolator_wrapper/simulation_extrapolator_wrapper.py) or whatever child class of this extrapolator class. This class merely runs the [extrapolator engine](https://github.com/c-morris/BGPExtrapolator) with the proper bash arguments. The output is stored in extrapolator_results_raw_round_1 or round_x.

Now that we have the raw output of the extrapolator (the local RIB), we generate the forwarding table in [tables.py](https://github.com/jfuruness/lib_bgp_data/blob/master/lib_bgp_data/extrapolator/wrappers/simulation_extrapolator_wrapper/tables.py) and save it to simulation_extrapolator_forwarding_round_1 or round_x. We do this in short by taking the most specific prefix in each prefix group. Specifically:
```
CREATE UNLOGGED TABLE {self.name} AS (
                   SELECT exr1.*
                    FROM {db.name} exr1
                    LEFT JOIN {db.name} exr2
                        ON exr1.asn = exr2.asn AND exr1.prefix >> exr2.prefix
                    WHERE exr2.asn IS NULL);
```

After we have the forwarding table, we go back to the test class. This now calls the store method [here](https://github.com/jfuruness/lib_bgp_data/blob/master/lib_bgp_data/simulations/simulator/subtables/output_subtables.py). This is basically just a wrapper class around the three tables that we have for ASes (edge, etc, top_100). For each of these tables, the data is generated from the forwarding tables and stored.

NOTE: for all the steps below, we do not count the attacker or the victim, since this could skew our results.

To do this, first we get the traceback data. This is essentially the data plane information. To get this information, we essentially trace back from any AS using the recieved_from_asn column in the forwarding table to bring each announcement back to it's origin. At the origin, the announcement's recieved_from_asn is a reserved ASN that is converted to hijacked (reached attacker), not hijacked (reached victim), or blackholed (disconnected/dropped). The conversion is done using the [Data_Plane_Conditions enum](https://github.com/jfuruness/lib_bgp_data/blob/master/lib_bgp_data/simulations/enums.py). The extrapolator engine ensures that the recieved_from_asn of the origin is always labelled this way. Note this this information is also subdivided into adopting and non adopting ASes.

Second, we get the control plane data. This is essentially what a network operator would see by looking at their local RIB if they deployed ROV. This functionality has not been used in a very long time, and while it most likely works, I wouldn't bother with it. Data plane is where the interesting results are and that is what matters in real life. Additionally, this is only the control plane in reference to ROV, so it may be different based on your routing policies.

Third, we get the hidden hijack data. Hidden hijacks are a phenomena discussed at length in our paper: ROV++ Improved Deployable Defense Against BGP Hijacking. I'm not going to bother going over it here. To be completely honest though, this was a theory that we had that was never verified. It was assigned to another co author and before they could verify it the the paper was published against my recommendation. So I'd be really wary when considering hidden hijack data.

Once we get this data, all the information is stored in a table called simulation_results. Check out [this file](https://github.com/jfuruness/lib_bgp_data/blob/master/lib_bgp_data/simulations/simulator/tables.py) for the schema, way too long to copy paste here. And yes I know it should be multiple tables, but I've never had the time to refactor this code.

# Usage
* [Table of contents](#table-of-contents)

NOTE: You will definitely need to read the long description to be able to understand how to use this properly. At least up until discussing the arguments.

## From the Command Line
Best way:
```bash
lib_bgp_data --simulator
```
For debugging:
```bash
lib_bgp_data --simulator --debug
```
This example must be run over the package, so cd into one directory above that package
```bash
python3 -m lib_bgp_data --simulator
```
## From a Script:


To initialize Simulator with default values:
```python
from lib_bgp_data import Simulator
simulator = Simulator()
```                 
To initialize Simulator with custom path, CSV directory, and logging level and database section:
```python
from logging import DEBUG
from lib_bgp_data import Simulator
simulator = Simulator(path="/my_custom_path",
                      csv_dir="/my_custom_csv_dir",
                      stream_level=DEBUG.
                      section="mydatabasesection")
```

Running the Simulator for ROV++ Sims:

```python
from lib_bgp_data import Simulator
# Attack classes
from lib_bgp_data import Subprefix_Hijack, Prefix_Hijack
# Adopt policies
from lib_bgp_data import Non_Default_Policies as Pols

sim = Simulator()
sim.run(percents=[0,5,10,20,40,60,80,100],
        num_trials=10,
        seeded_trial=None,
        deterministic=False,
        attack_types=[Subprefix_Hijack, Prefix_Hijack],
        adopt_policies=[Pols.ROVPP_V1, Pols.ROVPP_V2, Pols.ROVPP_V3],
        rounds=1,
        edge_hijack=True,
        etc_hijack=True,
        top_100_hijacks=False,
        # Only needs to be true the first time this is run
        redownload_base_data=True)
```

Below is an example of a script used to run EZ BGP security:

```python
from lib_bgp_data import Simulator as Sim
from lib_bgp_data import Simulation_Grapher as Grapher
from lib_bgp_data import Naive_Origin_Hijack
from lib_bgp_data import Intermediate_AS_Hijack_1
from lib_bgp_data import Intermediate_AS_Hijack_2
from lib_bgp_data import Intermediate_AS_Hijack_3
from lib_bgp_data import Intermediate_AS_Hijack_4
from lib_bgp_data import Intermediate_AS_Hijack_5
from lib_bgp_data import Non_Default_Policies
from lib_bgp_data import EZ_BGP_Extrapolator_Wrapper
from lib_bgp_data.simulations.simulation_grapher.enums import Policy_Combos
attacks_to_run = [
    Naive_Origin_Hijack,
    Intermediate_AS_Hijack_1,
#    Intermediate_AS_Hijack_2,
#    Intermediate_AS_Hijack_3,
#    Intermediate_AS_Hijack_4,
#    Intermediate_AS_Hijack_5
]
policies_to_run = [
    Non_Default_Policies.BGP,
    Non_Default_Policies.EZ_BGP_SEC_DIRECTORY_ONLY,
    Non_Default_Policies.EZ_BGP_SEC_COMMUNITY_DETECTION_LOCAL,
#    Non_Default_Policies.EZ_BGP_SEC_COMMUNITY_DETECTION_GLOBAL,
#    Non_Default_Policies.EZ_BGP_SEC_COMMUNITY_DETECTION_GLOBAL_LOCAL,
    Non_Default_Policies.BGPSEC,
    Non_Default_Policies.BGPSEC_TRANSITIVE
]
# Percent adoption
x_axis = "round_num"  # round_num, percent, or any other test info column
#x_axis = "percent"  # round_num, percent, or any other test info column
rounds = 5
if True:
    Sim().run(percents=[1, 50, 100],
              num_trials=10,
              # deterministic is slower but makes it determistic
              deterministic=False,
              # Seeded trial jumps to that specific trial displayed by progress bar
              seeded_trial=None,
    ### Anything below this line shouldn't need changing ###
              exr_cls=EZ_BGP_Extrapolator_Wrapper,
              #exr_cls=EZ_BGP_Sec_Ezr,
              attack_types=attacks_to_run,
              adopt_policies=policies_to_run,
              rounds=rounds,
              # local thresh
              extra_bash_args_1=[2, 3],
              # global thresh
              extra_bash_args_2=[None],
              # These are the subtables that can perform a hijacking
              edge_hijack=False,
              etc_hijack=True,
              top_100_hijack=False,
              # Redownloads relationships, as rank, exr
              redownload_base_data=False)
if True:
    Grapher().run(# Set this as a list if you want to limit pts graphed
                  # ex: to only graph percents 1 through 10: x_axis_pts=list(range(10))
                  policy_combos=[Policy_Combos.ALL],
                  x_axis_pts=list(range(1, rounds + 1)),  # Points to be plotted on the x axis as a list of ints
                  x_axis_column=x_axis)
```

# Design Choices
* [Table of contents](#table-of-contents)
* See [long-description](#long-description)

# Table Schema
* [Table of contents](#table-of-contents)

There are so many tables that I don't want to add this section unless someone is going to use it. Just use ```grep -R 'sql ='``` to find all the sql statements within the simulator.
