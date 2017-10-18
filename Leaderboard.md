This page tracks the performance of user algorithms for various tasks in gym. Previously, users can submit their scores directly to [gym.openai.com/envs](https://gym.openai.com/envs/), but it has been decided that a simpler wiki might do this task more efficiently.

This wiki page is a community driven page. Anyone can edit this page and add to it. We encourage you to contribute and modify this page and add your scores and links to your write-ups and code to reproduce your results. We also encourage you to add new tasks with the gym interface, but not in the core gym library (such as roboschool) to this page as well.

Links to videos are optional, but encouraged. Videos can be youtube, instagram, a tweet, or other public links. Write-ups should explain how to reproduce the result, and can be in the form of a simple gist link, blog post, or github repo.

We have begun to copy over the previous performance scores and write-up links over from the the [previous page](https://gym.openai.com/envs/). This is an ongoing effort, and we can use some help.

# Environments

## Classic control

### CartPole-v0

<img align="right" width="200" src="https://user-images.githubusercontent.com/8510097/31701291-3b9f3d94-b384-11e7-8ee1-70fb1e7deb63.PNG">
A pole is attached by an un-actuated joint to a cart, which moves along a frictionless track. The system is controlled by applying a force of +1 or -1 to the cart. The pendulum starts upright, and the goal is to prevent it from falling over. A reward of +1 is provided for every timestep that the pole remains upright. The episode ends when the pole is more than 15 degrees from vertical, or the cart moves more than 2.4 units from the center.

*CartPole-v0 defines "solving" as getting average reward of 195.0 over 100 consecutive trials.*

*This environment corresponds to the version of the cart-pole problem described by Barto, Sutton, and Anderson [Barto83].*

| User         | Episodes before solve | Write-up | Video | 
|--------------|-----------------------|----------|-------| 
| [n1try](https://github.com/n1try)        | 85                    | [writeup](https://gist.github.com/n1try/2a6722407117e4d668921fce53845432#file-dqn_cartpole-py)  |       | 
| [mbalunovic](https://github.com/mbalunovic)   | 306                   | [writeup](https://gist.github.com/mbalunovic/fb7392e2c09b2c3895a354c3ad36497e#file-cartpole_q_network-py)  |       | 
| [ruippeixotog](https://github.com/ruippeixotog) | 933                   | [writeup](https://gist.github.com/ruippeixotog/cde7cae770e72916e209b915521bb18f#file-cartpole_v0-py)  |       | 

### MountainCar-v0

<img align="right" width="200" src="https://user-images.githubusercontent.com/8510097/31701297-3ebf291c-b384-11e7-8289-24f1d392fb48.PNG">
A car is on a one-dimensional track, positioned between two "mountains". The goal is to drive up the mountain on the right; however, the car's engine is not strong enough to scale the mountain in a single pass. Therefore, the only way to succeed is to drive back and forth to build up momentum.

*MountainCar-v0 defines "solving" as getting average reward of -110.0 over 100 consecutive trials.*

*This problem was first described by Andrew Moore in his PhD thesis [Moore90].*

| User               | Episodes before solve | Write-up | Video | 
|--------------------|-----------------------|----------|-------| 
| [jing582](https://github.com/jing582)            | 1119                  |          |       | 
| [DaveLeongSingapore](https://github.com/DaveLeongSingapore) | 1967                  |          |       | 

### MountainCarContinuous-v0

<img align="right" width="200" src="https://user-images.githubusercontent.com/8510097/31701297-3ebf291c-b384-11e7-8289-24f1d392fb48.PNG">
A car is on a one-dimensional track, positioned between two "mountains". The goal is to drive up the mountain on the right; however, the car's engine is not strong enough to scale the mountain in a single pass. Therefore, the only way to succeed is to drive back and forth to build up momentum. Here, the reward is greater if you spend less energy to reach the goal

Here, this is the continuous version.

*MountainCarContinuous-v0 defines "solving" as getting average reward of 90.0 over 100 consecutive trials.*

*This problem was first described by Andrew Moore in his PhD thesis [Moore90].*

| User                                    | Episodes before solve | Write-up                                                                                        | Video | 
|-----------------------------------------|-----------------------|-------------------------------------------------------------------------------------------------|-------| 
| [Ashioto](https://github.com/Ashioto)   | 1                     | [writeup](https://gist.github.com/Ashioto/10ec680395db48ddac1ad848f5f7382c#file-actorcritic-py) |       | 
| [camigord](https://github.com/camigord) | 18                    | [writeup](https://gist.github.com/camigord/48d193a61c624a20071465bcf3504565#file-readme-md)     |       | 
| [lirnli](https://github.com/lirnli)     | 33                    | [writeup](https://gist.github.com/lirnli/d46639c867e1a4620fa3002326bd2f1f#file-ddpg-md)         |       | 


### Pendulum-v0
<img align="right" width="200" src="https://user-images.githubusercontent.com/8510097/31701471-726f54c0-b385-11e7-9f05-5c50f2affbb4.PNG">
The inverted pendulum swingup problem is a classic problem in the control literature. In this version of the problem, the pendulum starts in a random position, and the goal is to swing it up so it stays upright.

*Pendulum-v0 is an unsolved environment, which means it does not have a specified reward threshold at which it's considered solved.*

| User                                        | Best 100-episode performance | Write-up                                                                                            | Video | 
|---------------------------------------------|------------------------------|-----------------------------------------------------------------------------------------------------|-------| 
| [heerad](https://github.com/heerad)         | -134.48 ± 9.07               | [writeup](https://gist.github.com/heerad/1983d50c6657a55298b67e69a2ceeb44#file-ddpg-pendulum-v0-py) |       | 
| [ThyrixYang](https://github.com/ThyrixYang) | -136.16 ± 11.97              | [writeup](https://gist.github.com/ThyrixYang/0422de21ed1aa7de29f2c946eff78faf#file-cem_pendulum-py) |       | 
| [lirnli](https://github.com/lirnli)         | -152.24 ± 10.87              | [writeup](https://gist.github.com/lirnli/de83ef1cdf57b9ac030cc30aa231102f#file-ddpg-pendulum-v0-md) |       | 


## Box2D

## MuJoCo

### Walker2d-v1

<img align="right" width="200" src="https://user-images.githubusercontent.com/8510097/31702336-36cd4606-b38b-11e7-9b59-4d5018de8572.PNG">
Make a two-dimensional bipedal robot walk forward as fast as possible.

_Walker2d-v1 is an unsolved environment, which means it does not have a specified reward threshold at which it's considered solved._

_The robot model is based on work by Erez, Tassa, and Todorov [Erez11]._

| User | 100-Episode Average Score | Write-up | Video |
| --- | --- | --- | --- |
| [pat-coady](https://github.com/pat-coady/) | 7167.24 | [link](https://gist.github.com/pat-coady/e9aab9b1de85c28f5eff4d55d63db5cf#file-walker2d-ipynb) | [video](https://gym.openai.com/evaluations/eval_ntItD029SsiNvxn0WGJdw/) |
| [joschu](https://gist.github.com/joschu/) | 5594.75 | [link](https://gist.github.com/joschu/6de0710846dff7230543016fc7639f82#file-2-trpo-scripts-txt) | [video](https://gym.openai.com/evaluations/eval_3KevpXcVQnifFFwGX70xag/) |
| [songrotek](https://github.com/songrotek) | 1222.12 | [link](https://gist.github.com/songrotek/72a901b4570006f84a98dfa295555e75#file-ddpg) | [video](https://gym.openai.com/evaluations/eval_JYZtl35TryxzjnhJJIWA/) |
| [your name](https://github.com/your_github_name) | your score | [link](https://github.com/your_github_name/write_up) | [video](https://instagram.com/your_video/) |

## Roboschool

## Doom
