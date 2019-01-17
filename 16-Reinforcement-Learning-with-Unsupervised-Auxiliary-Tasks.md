augmenting a deep reinforcement learning agent with auxiliary control and reward prediction tasks
1. solving a host of reinforcement learning problems, each focusing on a distinct feature of the sensorimotor stream
2. overall objective is to maximise total performance across all these auxiliary tasks
3. Pixel changes - train agents that learn a separate policy for maximally changing the pixels in each cell of an n x n non-overlapping grid placed over the input image
4. Network features - train agents that learn a separate policy for maximally activating each of the units in a specific hidden layer. We refer to these tasks as feature control
5. An agent with a good representation of rewarding states, will allow the learning of good value functions, and in turn should allow the easy learning of a policy.