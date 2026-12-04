# Taxonomy of included studies (Step 22)

Counts are numbers of included papers; multi-valued fields can sum to more than N.


**Application context**

- real_urban_network: 101
- grid_network: 94
- arterial_corridor: 17
- isolated_intersection: 13

**Road users**

- private_vehicles: 225
- public_transport: 59
- cav_connected_vehicles: 31
- pedestrians: 13
- emergency_vehicles: 9

**RL family**

- value_based_deep: 141
- actor_critic: 23
- policy_gradient: 14
- hierarchical: 13
- model_based: 11
- meta_rl: 8
- llm_rl_hybrid: 7
- offline_rl: 5
- tabular: 3

**Agent architecture**

- multi_agent_cooperative: 208
- single_agent: 9
- centralised_multi_intersection: 8

**Coordination**

- neighbour_observation: 133
- explicit_communication: 32
- graph_attention: 24
- pressure_based: 18
- hierarchical: 9
- none: 9

**State**

- current_phase: 183
- queue_length: 103
- vehicle_count: 77
- waiting_time: 69
- cv_trajectory: 39
- speed: 35
- pressure: 24
- raw_camera: 13
- occupancy: 12
- phase_duration: 11
- position_matrix_image: 1

**Action**

- phase_selection: 200
- phase_duration: 25

**Reward**

- waiting_time: 201
- queue_length: 37
- pressure: 24

**Function approximator**

- mlp: 141
- attention_transformer: 39
- gnn: 26
- llm: 7
- cnn: 5
- rnn_lstm: 4
- table: 3

**Simulator**

- sumo: 222
- aimsun: 2
- cityflow: 1
- vissim: 1

**Baselines**

- fixed_time: 225
- rl: 166
- other_adaptive: 19
- max_pressure: 15
- actuated: 13
- scats_scoot: 2
- sotl: 1

**Deployment barriers**

- sim_to_real_gap: 219
- robustness: 196
- safety_compliance: 183
- multimodality: 51
- interpretability: 3

**Validation realism**

- VRL0 Synthetic simulation: 104
- VRL1 Real-geometry simulation: 77
- VRL2 Real-data simulation: 42
- VRL3 HIL / live-data shadow mode: 1
- VRL4 Field test: 1
- VRL5 Sustained deployment: 0

```mermaid
mindmap
  root((RL for traffic signal control))
    Application context
      real_urban_network (101)
      grid_network (94)
      arterial_corridor (17)
      isolated_intersection (13)
    Road users
      private_vehicles (225)
      public_transport (59)
      cav_connected_vehicles (31)
      pedestrians (13)
      emergency_vehicles (9)
    RL family
      value_based_deep (141)
      actor_critic (23)
      policy_gradient (14)
      hierarchical (13)
      model_based (11)
      meta_rl (8)
      llm_rl_hybrid (7)
      offline_rl (5)
      tabular (3)
    Agent architecture
      multi_agent_cooperative (208)
      single_agent (9)
      centralised_multi_intersection (8)
    Coordination
      neighbour_observation (133)
      explicit_communication (32)
      graph_attention (24)
      pressure_based (18)
      hierarchical (9)
      none (9)
    State
      current_phase (183)
      queue_length (103)
      vehicle_count (77)
      waiting_time (69)
      cv_trajectory (39)
      speed (35)
      pressure (24)
      raw_camera (13)
      occupancy (12)
      phase_duration (11)
      position_matrix_image (1)
    Action
      phase_selection (200)
      phase_duration (25)
    Reward
      waiting_time (201)
      queue_length (37)
      pressure (24)
    Function approximator
      mlp (141)
      attention_transformer (39)
      gnn (26)
      llm (7)
      cnn (5)
      rnn_lstm (4)
      table (3)
    Simulator
      sumo (222)
      aimsun (2)
      cityflow (1)
      vissim (1)
    Baselines
      fixed_time (225)
      rl (166)
      other_adaptive (19)
      max_pressure (15)
      actuated (13)
      scats_scoot (2)
      sotl (1)
    Deployment barriers
      sim_to_real_gap (219)
      robustness (196)
      safety_compliance (183)
      multimodality (51)
      interpretability (3)
    Validation realism
      VRL0 Synthetic simulation (104)
      VRL1 Real-geometry simulation (77)
      VRL2 Real-data simulation (42)
      VRL3 HIL / live-data shadow mode (1)
      VRL4 Field test (1)
      VRL5 Sustained deployment (0)
```
