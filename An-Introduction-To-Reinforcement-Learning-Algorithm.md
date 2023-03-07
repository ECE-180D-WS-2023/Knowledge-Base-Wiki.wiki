# **Introduction**
Reinforcement Learning(RL) was recently popularized after the AI program AlphaGo beat the human player Lee Sedol who is one of the strongest players in the history of Go.
<div style="align: center; text-align:center;">
    <img src="https://github.com/ECE-180D-WS-2023/Knowledge-Base-Wiki/blob/main/Images/Alex_image1.jpg" height="50%" width="50%" />
    <div class="caption">Fig.1  Documentary from Netflix for AlphaGo vs. Lee Sedol</div>
</div>
Not only Game AI, but also RL is widely applied in autonomous driving [(Shalev-Shwartz et al., 2016)](https://arxiv.org/abs/1610.03295) Robotics Tasks (S. Levine et al, 2015), Natural language processing (NLP)(Luketina et al, 2019), <sub><sup> ([Mnih et al. 2013](https://arxiv.org/pdf/1312.5602.pdf)) </sup></sub> and so on. This wiki article will talk about the popular and classic RL algorithms as an introduction to RL algorithms. 






# **What is reinforcement learning?**
Before moving to the RL algorithms, let’s talk about what reinforcement learning is. RL is about how intelligent agents ought to make sequential actions in an unknown environment through trial and error.  By the Markov property, each state is independent of the other states, then we basically state the environment in form of a Markov decision process(MDP), so we can frame all RL tasks as MDPs. There are main components in reinforcement learning from the picture below:
<div style="align: center; text-align:center;">
    <img src="https://github.com/ECE-180D-WS-2023/Knowledge-Base-Wiki/blob/main/Images/Alex_image2.png" height="50%" width="50%" />
    <div class="caption">Fig.2   The agent–environment interaction in a Markov decision process.</div>
</div>

1. **Agent**: the agent is the main player in reinforcement learning and is responsible for making decisions and learning from experience in the environment.
2. **Environment**: the environment provides the state of the system, defines the actions that the agent can take, and provides a reward signal based on the agent's actions.
3. **Reward Signal**: the reward signal is the key feedback mechanism in reinforcement learning that allows the agent to learn from experience and improve its policy over time.\
There are some key and potential elements that are not shown in the picture.
4. **Policy**: The policy is the mapping from states to actions that the agent takes. The policy defines the behavior of the agent in the environment and is updated over time as the agent receives feedback in the form of rewards.
5. **Value Function**: the value function is an important component of reinforcement learning that provides the agent with a way to estimate the expected long-term reward of its actions and to guide its decision-making.
6. **Model**: Optionally, the environment could be model-free, but different model-based environments have a significant impact on the performance of the reinforcement learning system.\
With all the components in the RL, that is time to combine them together to solve the tasks in real life by RL algorithms.




# **Why develop and research reinforcement learning algorithms?**

# **Challenges in Deep Reinforcement Learning:**

# **Conclusion**

# **Reference**