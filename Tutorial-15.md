# High-Throughput Computing on POWER

If you want to run more than a hundred or so calculations you enter the realm of high-throughput computing. Up to this amount the queue can handle your submissions but when we talk about 200 or 300 or even thousands of calculations you have to be a little more considerate of the system and other users. 

Here is an example of a submitter script. Assuming you prepare all the necessary files for calculations in separate folders beneath the directory you are in now (see [tutorial 14](https://github.com/bmd-lab/tutorials/wiki/tutorial-14)) you can run the following code as a file in a TMUX session (see [tutorial 9](https://github.com/bmd-lab/tutorials/wiki/tutorial-9)).

```bash
#!/bin/bash

for f in */
        do [ -d $f ] && cd ${f} && if grep -sq Voluntary "OUTCAR"
        then
                echo "${f} completed succesfully"
        else
                echo "${f} not completed. Checking queue"
                if [ $(squeue | grep "lee" | wc -l) -lt 20 ]
                then
                        echo "there are fewer than 20 jobs in the queue. Submitting..."
                        sbatch dvory.script
                        sleep 60
                else
                        echo "queue is full, waiting to submit"
                        sleep 180
                        echo "slept"
                        sbatch dvory.script
                fi
        fi
        cd -
done
```