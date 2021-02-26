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
    b. We first set up the test. This involves randomly selecting the attacker, victim, and adopting ASes. The attacker and victims information is saved into a table called mrt_w_metadata. The adopting ases information is saved in the edge_ases, etc_ases, and top_100_ases tables.
    c. 







1. Make an API call to:
    * http://data.caida.org/datasets/as-relationships/serial-2/
    * Handled in _get_urls function
    * This will return the URL of the file that we need to download
    * In that URL we have the date of the file, which is also parsed out
    * The serial 2 data set is used because it has multilateral peering
    * which appears to be the more complete data set
2. Then the Relationships_File class is then instantiated
3. The relationship file is then downloaded
    * This is handled in the utils.download_file function
4. Then the file is unzipped
    * handled by utils _unzip_bz2
5. The relationship file is then split into two
    * Handled in the Relationships_File class
    * This is done because the file contains both peers and customer_provider data.
    * The file itself is a formatted CSV with "|" delimiters
    * Using grep and cut the relationships file is split and formatted
    * This is done instead of regex because it is faster and simpler
6. Then each CSV is inserted into the database
    * The old table gets destroyed first
    * This is handleded in the utils.csv_to_db function
    * This is done because the file comes in CSV format
    * Optionally data can be inserted into ROVPP tables for the ROVPP simulation
# Usage
* [Table of contents](#table-of-contents)

## From the Command Line
Best way:
```bash
lib_bgp_data --relationships_parser
```
For debugging:
```bash
lib_bgp_data --relationships_parser --debug
```
This example must be run over the package, so cd into one directory above that package
```bash
python3 -m lib_bgp_data --relationships_parser
```
## From a Script:
Initializing the Relationships Parser:
The Defaults for the Relationships Parser are:

| Parameter    | Default                             | Description                                                                                                       |
|--------------|-------------------------------------|-------------------------------------------------------------------------------------------------------------------|
| name         | ```self.__class__.__name__```     | The purpose of this is to make sure when we clean up paths at the end it doesn't delete files from other parsers. |
| path         | ```"/tmp/bgp_{}".format(name)```     | Not used                                                                                         |
| csv_dir      | ```"/dev/shm/bgp_{}".format(name)``` | Path for CSV files, located in RAM                                                                                |
| stream_level | ```logging.INFO```                        | Logging level for printing                                                                                        |
| section | ```"bgp"  ```                      | database section to use                                                                                      |
> Note that any one of the above attributes can be changed or all of them can be changed in any combination


To initialize Relationships_Parser with default values:
```python
from lib_bgp_data import Relationships_Parser
relationships_parser = Relationships_Parser()
```                 
To initialize Relationships_Parser with custom path, CSV directory, and logging level and database section:
```python
from logging import DEBUG
from lib_bgp_data import Relationships_Parser
relationships_parser = Relationships_Parser(path="/my_custom_path",
                                            csv_dir="/my_custom_csv_dir",
                                            stream_level=DEBUG.
                                            section="mydatabasesection")
```
Running the Relationships_Parser:

To run the Relationships Parser with defaults:
```python
from lib_bgp_data import Relationships_Parser
Relationships_Parser().run()
```
To run the Relationships Parser for with a specific URL:
```python
from lib_bgp_data import Relationships_Parser
Relationships_Parser().run(url="my_specific_url")
```

# Design Choices
* [Table of contents](#table-of-contents)
* CSV insertion is done because the relationships file is a CSV
* Dates are stored and checked to prevent redoing old work
* An enum was used to make the code cleaner in relationship_file
    * Classes are more messy in this case
# Table Schema
* [Table of contents](#table-of-contents)
* These tables contains information on the relationship data retrieved from http://data.caida.org/datasets/as-relationships/serial-2/
* Unlogged tables are used for speed
#### provider_customers Table Schema:
* [Relationships Table Schema](#table-schema)

* Contains data for customer provider pairs
* provider_as: Provider ASN *(bigint)*
* customer_as: Customer ASN (*bigint)*
* Create Table SQL:
    ```
    CREATE UNLOGGED TABLE IF NOT EXISTS
        provider_customers (
            provider_as bigint,
            customer_as bigint
        );
    ```
#### peers Table Schema:
* [Relationships Table Schema](#table-schema)

* Contains data for peer pairs
* peer_as_1: An ASN that is a peer *(bigint)*
* peer_as_2: An ASN that is another peer *(bigint)*
* Create Table SQL:
    ```
    CREATE UNLOGGED TABLE IF NOT EXISTS
        peers (
            peer_as_1 bigint,
            peer_as_2 bigint
        );
    ```
#### ASes Table Schema:
* [Relationships Table Schema](#table-schema)

* Contains data for peer pairs
* asn: An ASN *(bigint)*
* as_type: An AS type to indicate policy it adopts, such as ROV, ROV++, etc. Used for ROV++. Numbers are from an enum called Policies. Numbers are used for faster SQL joins *(bigint)*
* Create Table SQL:
    ```
        CREATE UNLOGGED TABLE IF NOT EXISTS ases AS (
                 SELECT customer_as AS asn, 'bgp' AS as_type,
                    FALSE AS impliment FROM (
                     SELECT DISTINCT customer_as FROM provider_customers
                     UNION SELECT DISTINCT provider_as FROM provider_customers
                     UNION SELECT DISTINCT peer_as_1 FROM peers
                     UNION SELECT DISTINCT peer_as_2 FROM peers) union_temp
                 );
    ```
##### as_connectivity Table Schema:
* [Relationships Table Schema](#table-schema)

* Contains connectivity information for all ASes
* asn: An ASes ASN *(bigint)*
* connectivity: number of customers + number of peers *(integer)*
* Create Table SQL:
    ```
    CREATE UNLOGGED TABLE IF NOT EXISTS
              rovpp_as_connectivity AS (
              SELECT ases.asn AS asn,
              COALESCE(cp.connectivity, 0) + 
                COALESCE(p1.connectivity, 0) + 
                COALESCE(p2.connectivity, 0)
                  AS connectivity
              FROM rovpp_ases ases
              LEFT JOIN (SELECT cp.provider_as AS asn,
                         COUNT(cp.provider_as) AS connectivity
                         FROM rovpp_customer_providers cp
                         GROUP BY cp.provider_as) cp
              ON ases.asn = cp.asn
              LEFT JOIN (SELECT p.peer_as_1 AS asn,
                         COUNT(p.peer_as_1) AS connectivity
                         FROM rovpp_peers p GROUP BY p.peer_as_1) p1
              ON ases.asn = p1.asn
              LEFT JOIN (SELECT p.peer_as_2 AS asn,
                         COUNT(p.peer_as_2) AS connectivity
                         FROM rovpp_peers p GROUP BY p.peer_as_2) p2
              ON ases.asn = p2.asn
              );
    ```    