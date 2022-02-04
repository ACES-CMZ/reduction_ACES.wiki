# Contents
[Getting started](https://github.com/ACES-CMZ/reduction_ACES/wiki/ACES-data-QA-guide#getting-started)

[Weblog review](https://github.com/ACES-CMZ/reduction_ACES/wiki/ACES-data-QA-guide#weblog-review)

[Manual image inspection](https://github.com/ACES-CMZ/reduction_ACES/wiki/ACES-data-QA-guide#manual-image-inspection)

[Updating the GitHub issues](https://github.com/ACES-CMZ/reduction_ACES/wiki/ACES-data-QA-guide#updating-the-github-issues)

# Getting started
* All ACES Execution Blocks (EBs) can be found here: [https://github.com/ACES-CMZ/reduction_ACES/projects/1](https://github.com/ACES-CMZ/reduction_ACES/projects/1) 
* EBs that are in the [Delivered Execution Blocks](https://github.com/ACES-CMZ/reduction_ACES/projects/1#column-16689601) column are ready for QA.
* Ideally, we would like at least 2 people to perform independent QA per EB. If you see any EBs with fewer than 2 user icons in the lower right, please consider assigning yourself to them. To do this, click on the EB and you should see a section for `Assignees`. Click on the gear icon next to this and assign yourself. If you do not see this option, visit this link and request to join the team: [https://github.com/orgs/ACES-CMZ/teams/data-reduction-wp1](https://github.com/orgs/ACES-CMZ/teams/data-reduction-wp1). Once approved, you should now be able to assign yourself (or others).

# Weblog review
Our datasets are automatically processed and imaged by the ALMA pipeline, which produces a detailed weblog that can be reviewed to check what the pipeline did, and to look for any potential issues that may or may not have been flagged by the pipeline.

Each EB issue has a check-list for tracking purposes. On this list you should see a hyperlink that will take you to the weblog for that EB.

### Task warnings
The easiest place to begin the weblog review is in the "By Task" tab at the top of the page. This will show you a list of the tasks executed by the pipeline, along with a QA score and any relevant warnings for each task. See the example below:

![](https://github.com/d-l-walker/ACES_personal/blob/main/wiki_images/Screenshot%202022-02-03%20at%2017.22.04.png)

The main things to look out for here are warnings and low QA scores. In the above example, there are two amber warnings and one red. Amber warnings aren't always serious, but you should look into the task output to check. In this particular example, the two amber warnings are both related to an issue with the phase calibrator that is being discussed here: [https://github.com/ACES-CMZ/reduction_ACES/issues/6#issuecomment-1007434917](https://github.com/ACES-CMZ/reduction_ACES/issues/6#issuecomment-1007434917).

The red warning in the above is a severe one: `QA tclean stopped to prevent divergence (stop code 5). Field: Sgr_A_star SPW: 24`. This is telling us that the cleaning started to diverge during the imaging process for the data cube for spectral window 24, and it will therefore need to be re-imaged. The peak intensity map below shows some weird structure that suggests divergence. 

![](https://github.com/d-l-walker/ACES_personal/blob/main/wiki_images/Screenshot%202022-02-03%20at%2017.35.41.png)

As a good example, check out the discussion and figures regarding divergence and how to address this in this issue: [https://github.com/ACES-CMZ/reduction_ACES/issues/8#issuecomment-969666330](https://github.com/ACES-CMZ/reduction_ACES/issues/8#issuecomment-969666330).

### Pipeline images

# Manual image inspection

# Updating the GitHub issues