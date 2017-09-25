# Summarizing a Job with TOKIO

One of the most obvious use cases of TOKIO is to determine why a job of interest was slow.  To this end, the `bin/summarize_job.py` tool tries to grab all of the data for a particular job and present it to assist in diagnosis.  Unfortunately, because this script touches a lot of data sources, it has some very specific input requirements.

To look up an arbitrary job that _does not have a Darshan log_, one would...

## Step 1. Define a few environment variables

A few data sources require access to the NERSC jobs database.  Populate the following environment variables with the appropriate credentials:

    export NERSC_JOBSDB_HOST=
    export NERSC_JOBSDB_USER=
    export NERSC_JOBSDB_PASSWORD=
    export NERSC_JOBSDB_DB=jobs

Due to a few non-technical reasons, you *may* have to export the following environment variables:

    export PYTOKIO_LFSSTATUS_FULLNESS_FILE=osts_edison.txt
    export PYTOKIO_LFSSTATUS_MAP_FILE=ost-map_edison.txt

If you get an error that reads

    Exception: No OST health files (osts.txt) found in /global/project/projectdirs/pma/www/daily/2017-09-22 for 2017-09-22 15:57:25

in the following step, just unset those variables and try again.

## Step 2. Run the `summarize_job.py` tool:

    ./bin/summarize_job.py \
        --start-time "2017-09-22 15:57:25" \
        --end-time "2017-09-22 16:16:38" \
        --topology=~glock/src/git/tokio-abc/utils/cori.xtdb2proc \
        --concurrentjobs \
        --ost \
        --json \
        --file-system cscratch \
        --slurm-jobid 6964743 \
        --jobhost=cori \

Breaking this down,

* `--start-time` and `--end-time` are the start and end time of the job.  Normally this is extracted from the Darshan log.
* `--topology=...` specifies the path to a file containing the output of `xtdb2proc`
* `--concurrentjobs` specifies that you want information from the Nersc jobs database pertaining to how many _other_ jobs were running at the same time as this job of interest
* `--ost` specifies that you want to see information about how full and healthy the OSTs were.  This only works on Lustre.
* `--json` specifies you want the output pretty-printed as json.  The default is a CSV which is not very human readable.
* `--file-system` is the logical name of the file system.  This is defined in `tokio/site.json` as the `fsname_to_h5lmt_file` parameters; valid values are `scratch1`, `scratch2`, `scratch3`, or `cscratch`.
* `--slurm-jobid` is the Slurm jobid.  This is normally extracted from the Darshan log, and it is required if you want to use `--topology` (to retrieve the node list that this job used) or `--concurrentjobs` (to retrieve overlapping jobs from the NERSC jobs database)
* `--jobhost` is either `cori` or `edison` at NERSC.  It is used with `--concurrentjobs` to identify the system to which the `--slurm-jobid` parameter corresponds.

The output should look something like:

    [
        {
            "_datetime_end": 1506096998.0, 
            "_datetime_start": 1506095845.0, 
            "_file_system": "cscratch", 
            "_jobid": "6964743", 
            "fshealth_ost_actual_timestamp": 1506120901, 
            "fshealth_ost_avg_full_kib": 78405562392, 
            "fshealth_ost_avg_full_pct": 65.33004735473787, 
            "fshealth_ost_avg_overloaded_ost_per_oss": 0.0, 
            "fshealth_ost_avg_overloaded_overload_factor": 1.0, 
            "fshealth_ost_count": 248, 
            "fshealth_ost_failures_lead_secs": 144.0, 
            "fshealth_ost_fullness_lead_secs": 144.0, 
            "fshealth_ost_least_full_id": 186, 
            "fshealth_ost_least_full_kib": 72770554400, 
            "fshealth_ost_least_full_name": "OST00ba", 
            "fshealth_ost_least_full_pct": 60.63477666563625, 
            "fshealth_ost_most_full_id": 80, 
            "fshealth_ost_most_full_kib": 92668541236, 
            "fshealth_ost_most_full_name": "OST0050", 
            "fshealth_ost_most_full_pct": 77.2144220709024, 
            "fshealth_ost_next_timestamp": 1506120902, 
            "fshealth_ost_overloaded_oss_count": 0, 
            "fshealth_ost_overloaded_ost_count": 0, 
            "fshealth_ost_overloaded_pct": 0.0, 
            "fshealth_ost_requested_timestamp": 1506121045, 
            "jobsdb_concurrent_jobs": 3178, 
            "jobsdb_concurrent_nodehrs": 4256.083611111111, 
            "jobsdb_concurrent_nodes": 14872, 
            "lmt_ave_bytes_read_per_timestep": 132604628.22048053, 
            "lmt_ave_bytes_written_per_timestep": 169878804.18276486, 
            "lmt_ave_gibs_read_per_timestep": 0.12349768376022627, 
            "lmt_ave_gibs_written_per_timestep": 0.1582119652840913, 
            "lmt_ave_mds_cpu": 10.13945379789926, 
            "lmt_ave_oss_cpu": 1.7876569897535257, 
            "lmt_frac_missing": 0.002915095657031141, 
            "lmt_frac_zero_read": 0.0940685658427594, 
            "lmt_frac_zero_written": 0.0068949867336964114, 
            "lmt_max_mds_cpu": 20.975899999999999, 
            "lmt_max_oss_cpu": 64.419799999999995, 
            "lmt_tot_bytes_read": 7596653941494.892, 
            "lmt_tot_bytes_written": 9732016934022.236, 
            "lmt_tot_gibs_read": 7074.935307255845, 
            "lmt_tot_gibs_written": 9063.647067195025, 
            "topology_job_avg_radius": 3.4138425546082707, 
            "topology_job_max_radius": 5.120763831912406, 
            "topology_job_min_radius": 2.5603819159562025
        }
    ]

Unfortunately there is no documentation for these counters, so contact the TOKIO developers if you need help.  Once the counter names stabilize, they will be documented here and within the tool itself.