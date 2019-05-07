# Welcome to the Pictionary wiki!

## Here are some related work explained!!!

### CODRAW: COLLABORATIVE DRAWING AS A TESTBED FOR GROUNDED GOAL-DRIVEN COMMUNICATION
### Jin-Hwa Kim Nikita Kitaev
* collaborative task that contains language, vision, and action in a virtual environment
* Teller sees a scene and describes it to drawer via a chatbox
* Drawer uses this information to place clip art in canvas to re-create the scene
![](https://github.com/kiruthika-k/Pictionary/blob/master/git_wiki/codraw_img3.PNG)
* CoDraw dataset1 of ~10K variable-length dialogs consisting of ~138K messages with the drawing history at each step of the dialog.
* Scene similarity used to evaluate
* Teller is either
  * script(replaying human message)
  * Rule based nearest neighbour
       * Fixed order of objects to describe and  nearest neighbor lookup in database for description given clipart
  * scene2seq
       * conditional language model
       * LSTM with information about the ground-truth scene is incorporated both before and after each LSTM cell using attention mechanism
       * The availability of drawings at each round of the recorded dialogs is used to form an auxiliary loss based on predicting these drawings => keep track of which clipart already drawn 
       * fine-tune with RL <= maintain long-term strategy for long dialog (trained with REINFORCE)
       * output => word/next utterance token/stop
       * change in scene symmetric metric  is reward (no change gives penality)
![](https://github.com/kiruthika-k/Pictionary/blob/master/git_wiki/codraw_img2.PNG)
* Drawer is either
  * Human
  * Rule based nearest neighbour
       * searches database for nearest neighbour of cip-art for teller utterance
  * Neural Network
       * teller's most recent message => bidirectional LSTM => feedforward neural network => action
       * assume current state of canvas captures all information of previous dialog
![](https://github.com/kiruthika-k/Pictionary/blob/master/git_wiki/codraw_img.PNG)
* cross-talk training and evaluation protocol
  * A pair of agents can get perfect score by using a communication not resembling natural language.
  * co-adaptation due to:
      * using training data as code book (seen in nearest neighbor method)
      * in RL joint training causes co-adaptation
  * limiting co-adaptation:
      * crosstalk -  training data split in half => joint training process for each agent separately on each half of data but evaluation cross pairs these separately trained agents.
      * => learning generalizable language

#### Difference from pictionary
* information from drawer to guesser not teller to drawer
* communication by drawing and target is word not v.v.

### Learning to Paint with Model-based Deep Reinforcement Learning Zhewei Huang
* To teach machines to paint like human painters, who can use a few strokes
* combines the neural renderer and model-based Deep Reinforcement Learning
![](https://github.com/kiruthika-k/Pictionary/blob/master/git_wiki/paint1.PNG)
* painting like humans <= the agent to have the ability to decompose the given target image into strokes spatially then paint them on the canvas in correct order => RL
* fine-grained stroke parameter space, including stroke location and color => Deep Deterministic Policy Gradient (DDPG) is designed for handling continuous action space.
* efficient painting simulator => use neural network to train an end-to-end renderer which directly maps stroke parameters to stroke paintings.
![](https://github.com/kiruthika-k/Pictionary/blob/master/git_wiki/paint2.PNG)
