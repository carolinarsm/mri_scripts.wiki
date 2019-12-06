Dear Carolina,

 

Here is my rough scripts to BIDSify the data (I launched this on the server) :

https://github.com/leotozzi88/mri_scripts/blob/master/nimstobids2_reward.sh

 

The scripts makes some assumptions on how Patrick organized the data in the “Raw” folder in the CONNECTOME folder. It copy-pastes some dummy json files (attached) and adapts them for each subject.

 

The structural we need are:

    T1 PROMO
    T2 PROMO

 

The fMRI tasks we need are:

    Emotion
    Gambling
    Working memory
    Resting state 1 pe0
    Resting state 1 pe1
    Resting state 2 pe0
    Resting state 2 pe1

 

The diffusion we need is:

    79 directions pe0
    79 directions pe1
    81 directions pe0
    81 directions pe1

 

I cut the first two volumes of the functional runs and also keep only the last volume of the fieldmaps (for some reason they have more than one volume).  The first two volumes of fMRI take 8.52 s , which is the time that should be subtracted from the task regressors. On how to obtain the task regressors, I think Patrick made some scripts for that. Ideally, they should be calculated from the logfiles for each subject (my script does not do that). Also, since we had some problems in the past with inconsistencies of bvals/bvecs for the diffusion, you will see my script “hard codes” them. This is also probably an issue any longer and the bvals/bvecs downloaded from Flywheel should be correct, so ideally the BIDSifier should take the bvals/bvecs from there.

Let me know if you need more specifics,

 

 

 

Leonardo Tozzi, MD, PhD

Williams PanLab | Postdoctoral Researcher
