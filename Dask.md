Notes about running a small Dask/Distributed cluster in a single CoCalc project for prototyping and educational use.

## Start cluster

0. Create a terminal, e.g. `dask.term`
1. Use the split buttons at the top right to split it horizontally and vertically into 4 panels.
2. Start the Scheduler in the first terminal panel

       dask-scheduler

3. Start three works in the other 3 panels
   
       dask-worker tcp://192.168.62.218:8786 --nthreads 1 --nprocs 1 --memory-limit 300M

## Connect with a client

...