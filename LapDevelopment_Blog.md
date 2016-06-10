# Week 23

We just put the new scheme for per-tool job defaults and custom resource
specifications into production. The USIT-specific drmaa\_usit.py now
resides outside of the Galaxy tree, and the resource specifications from
tools/resources.xml and tools/jobs.xml appear to be taking effect. One
way of testing these is via the new ‘driver’ tool in the ‘test’
category, which simply invokes the top-level LAP driver and makes it
report the run-time environment, e.g. LAP and SLURM environment
variables.
