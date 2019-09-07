The Data Generator class consists of the following functions and the use of each of them is described alongside them.<br><br>

1. parse_configurations : user configurable parameters are defined in a separate file named config.ini. This file lies in the configurations directory in our project workspace. In case if user does not provide any parameter it should be replaced by default parameters which are defined by the programmers in a separate json file. This functions help us parse the configuration file and generate a globally accessible parameter dictionary for information access

2. parse_json : This function parses a json file

3. get_directory_paths : This function is used to get all the paths in the user workspace. This includes but is not limited to logs path, configurations path, code path, output path, temp path, binary path, etc.

4. get_data : This function is used to read raw data from the data directory and get the train-valid-test split or it can be used to load data already split from the binaries file stored in the binaries directory.

