# Reproduction How To

To reproduce the experiments presented by the paper, follow the next steps:

1. Download NetLogo ([click here](https://ccl.northwestern.edu/netlogo/download.shtml)). **ATTENTION**: The required version is 5.3.1. The simulation does not work well in the web version.

2. Install NetLogo in your machine following the installation instructions of the NetLogo Website.

3. Download the source code from the repository (folder /source/original_algorithm.zip)

4. Unzip the downloaded file (one folder called Swarm_Original will be created)

5. Four main files (.nlogo) can be found inside the directory created:

          * swarm-gap-antecipado.nlogo (original swarm-gap algorithm)

          * swarm-gap-loop_antecipado.nlogo (AL algorithm)

          * swarm-gap-loop-limite.nlogo (LAL algorithm)

          * swarm-gap-loop-ordenado.nlogo (SAL algorithm)

6. After open one of then (per time), in NetLogo, you can access (in the main screen of NetLogo) all dependences and other files used. This access can be done through the INCLUDE tab function that is seen when it is chosen CODE tab. The files included share resources and functions among then.



# Replication How To

To reproduce the original experiment that propose a new approach in dynamic scenario, just follow similar steps shown previously, only changing the source code package to _**modified_algoritm.zip**_