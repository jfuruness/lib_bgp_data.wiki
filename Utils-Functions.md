[lib\_bgp\_data](https://github.com/jfuruness/lib_bgp_data/wiki)

[lib\_bgp\_data](https://github.com/jfuruness/lib_bgp_data/wiki/utils)

Below is a quick list of functions that might be helpful. For more in depth explanations please view the utils file and the functions themselves:
* Pool: A Context manager for multiprocessing pathos pools
* Delete files: A decorator that can delete files before and after a function call
* low overhead log: prints without logging overhead, useful for multiprocessing.
* Progress bar: Makes a custom progress bar, better than tqdm for mrt_parser
* now: Returns current time
* get_default_start: Gets the default start time
* get_default_end: Gets default end time
* set_common_init_args: Sets paths and logger
* download_file: Downloads a file after waiting x seconds
* delete_paths: Deletes anything, dir_path or file_path, or lists of either, that is passed to this function
* clean_paths: Deletes paths and recreates them
* end_parser: Prints end data for parser
* unzip_bz2: Unzips a bz2 file
* write_csv: Writes a csv file
* csv_to_db: Copies a csv into the database
* rows_to_db: Inserts data into a csv and then the database
* get_tags: Gets html tags
* get_json: Gets json with url and headers specified
* get_lines_in_file: Returns number of lines in any given file
* run_cmds: Runs bash commands with proper logging
* replace_lines: Replaces lines in file, mostly for installs