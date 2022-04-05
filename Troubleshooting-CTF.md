If you encounter an unexpected error, test failure, or other issue with CTF, here are some steps to help identify the problem.

## Gathering Information

First, enable debug logging in your config and run again:
```
[logging]

# What level of logging?
# ERROR : only show error logs - very minimal output
# INFO :  only show  info, warning, error, and critical logs
# DEBUG:  show all logs!
log_level = DEBUG
```

If the issue involves [CCDD data types](CTF-CCDD-JSON-file-formats), also enable CCSDS debug logging:
```
[cfs]

# Log CCSDS Import Process (Logs all messages parsed from CCSDS Data Directory)
log_ccsds_imports = true
```

If the issue involves handling _received_ messages, you may also want to enable telemetry debug logging:
```
[cfs]

# Log every telemetry packet received?
telemetry_debug = true
```

Check the logs from _before_ the problem arises for anything unexpected, especially atypical `ERROR` or `WARNING` log statements or exceptions.

## Common Issues

* If the issue is new, ie the same test used to work, ensure that you are using the [latest release of CTF](https://github.com/nasa/CTF/releases), and check the release notes in the main ReadMe for any relevant changes. If you have recently updated CTF, run the upgrade script in `ctf/tools` against your test scripts and config files and note any changes that were made.

* If the error happens while using the CTF Editor, try running CTF directly from the command line to see if anything changes.

* If there is an error while parsing CCDD files (`ccdd_export_reader` or `ccsds_interface`) before the test starts, inspect the relevant files and compare their contents to the those provided in the sample workspace to ensure you are using the correct format and syntax.

* If a verification instruction (such as `CheckEvent`) unexpectedly fails, check the logs to see if the packet was received, or if there is any error mentioning the MID. The line `Receiving Packet for Data Type: ...` will be logged the first time a packet for any given MID is successfully received; if this statement is not found no such packet was received. Also check instruction timing by comparing timestamps from the test and telemetry logs, as both the `wait` and the `verify_timeout` (or default `ctf_verification_timeout`) affect the time window for verification. Timestamps in the telemetry log are in seconds since the start of the test.

* If `EnableCfsOutput` fails (usually by timing out), verify that you are providing the right IP and port, and that cFS has started. On Linux, check for any persisting instances of cFS with `ps -aux | grep core` and kill them if necessary.

* If `SendCfsCommand` fails, verify that you are providing the correct `args` corresponding to the definition in the CCDD JSON file, including structure, spelling, and data type.

* If `RegisterCfs` fails or the first cFS instruction fails preceded by `Failed to configure CFS target(s) from config file`, there was a problem with the config file, usually in the cFS target section. Errors starting with `Config value ... does not exist or is not the right type` or `Validation error - invalid field ...` will indicate which values caused the failure. All config fields for a given CFS protocol are required even if not used, however the `[cfs]` section may be used to provide default values for other targets.

* Errors starting with `Error Applying Function` usually mean that instruction parameters in `data` were invalid or missing, unless there are other errors logged immediately above.

If these steps do not uncover the issue or something else is wrong, check the **FAQ** section near the end of the **Software User's Guide**.

## Reporting Issues

If you still cannot resolve the issue or believe you have found a bug in CTF, please **enable all debug logging** and send us your full **test script, config file, output directory** (`Run_<datetime>`), and if the issue involves a certain data type or MID, the associated **CCDD JSON file(s)**. You may either [open an issue on GitHub](https://github.com/nasa/CTF/issues), or send the files to us directly depending on the content. Please be mindful of open-source vs sensitive data when attaching files.