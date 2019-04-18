Here is a synopsis of the environments as of 2019-03-17, in order by space dimensionality.  See discussion and code in [Write more documentation about environments: Issue #106](https://github.com/openai/gym/issues/106).

|Environment Id|Observation Space|Action Space|Reward Range|tStepL|Trials|rThresh
|---|---|---|---|---|---|---|
| [MountainCar-v0](https://gym.openai.com/envs/MountainCar-v0)|Box(2,)|Discrete(3)|(-inf, inf)|200|100|-110.0|
| [MountainCarContinuous-v0](https://gym.openai.com/envs/MountainCarContinuous-v0)|Box(2,)|Box(1,)|(-inf, inf)|999|100|90.0|
| [Pendulum-v0](https://gym.openai.com/envs/Pendulum-v0)|Box(3,)|Box(1,)|(-inf, inf)|200|100|None|
| [CartPole-v0](https://gym.openai.com/envs/CartPole-v0)|Box(4,)|Discrete(2)|(-inf, inf)|200|100|195.0|
| [CartPole-v1](https://gym.openai.com/envs/CartPole-v1)|Box(4,)|Discrete(2)|(-inf, inf)|500|100|475.0|
| [Acrobot-v1](https://gym.openai.com/envs/Acrobot-v1)|Box(6,)|Discrete(3)|(-inf, inf)|500|100|-100.0|
| [LunarLander-v2](https://gym.openai.com/envs/LunarLander-v2)|Box(8,)|Discrete(4)|(-inf, inf)|1000|100|200|
| [LunarLanderContinuous-v2](https://gym.openai.com/envs/LunarLanderContinuous-v2)|Box(8,)|Box(2,)|(-inf, inf)|1000|100|200|
| [MemorizeDigits-v0](https://gym.openai.com/envs/MemorizeDigits-v0)|Box(24, 32, 3)|Discrete(10)|(-inf, inf)|None|100|20|
| [BipedalWalker-v2](https://gym.openai.com/envs/BipedalWalker-v2)|Box(24,)|Box(4,)|(-inf, inf)|1600|100|300|
| [BipedalWalkerHardcore-v2](https://gym.openai.com/envs/BipedalWalkerHardcore-v2)|Box(24,)|Box(4,)|(-inf, inf)|2000|100|300|
| [CubeCrash-v0](https://gym.openai.com/envs/CubeCrash-v0)|Box(40, 32, 3)|Discrete(3)|(-inf, inf)|None|100|0.9|
| [CubeCrashSparse-v0](https://gym.openai.com/envs/CubeCrashSparse-v0)|Box(40, 32, 3)|Discrete(3)|(-inf, inf)|None|100|0.9|
| [CubeCrashScreenBecomesBlack-v0](https://gym.openai.com/envs/CubeCrashScreenBecomesBlack-v0)|Box(40, 32, 3)|Discrete(3)|(-inf, inf)|None|100|0.9|
| [CarRacing-v0](https://gym.openai.com/envs/CarRacing-v0)|Box(96, 96, 3)|Box(3,)|(-inf, inf)|1000|100|900|
| [Adventure-ram-v0](https://gym.openai.com/envs/Adventure-ram-v0)|Box(128,)|Discrete(18)|(-inf, inf)|10000|100|None|
| [Adventure-ram-v4](https://gym.openai.com/envs/Adventure-ram-v4)|Box(128,)|Discrete(18)|(-inf, inf)|100000|100|None|
| [Adventure-ramDeterministic-v0](https://gym.openai.com/envs/Adventure-ramDeterministic-v0)|Box(128,)|Discrete(18)|(-inf, inf)|100000|100|None|
| [Adventure-ramDeterministic-v4](https://gym.openai.com/envs/Adventure-ramDeterministic-v4)|Box(128,)|Discrete(18)|(-inf, inf)|100000|100|None|
| [Adventure-ramNoFrameskip-v0](https://gym.openai.com/envs/Adventure-ramNoFrameskip-v0)|Box(128,)|Discrete(18)|(-inf, inf)|400000|100|None|
| [Adventure-ramNoFrameskip-v4](https://gym.openai.com/envs/Adventure-ramNoFrameskip-v4)|Box(128,)|Discrete(18)|(-inf, inf)|400000|100|None|
| [AirRaid-ram-v0](https://gym.openai.com/envs/AirRaid-ram-v0)|Box(128,)|Discrete(6)|(-inf, inf)|10000|100|None|
| [AirRaid-ram-v4](https://gym.openai.com/envs/AirRaid-ram-v4)|Box(128,)|Discrete(6)|(-inf, inf)|100000|100|None|
| [AirRaid-ramDeterministic-v0](https://gym.openai.com/envs/AirRaid-ramDeterministic-v0)|Box(128,)|Discrete(6)|(-inf, inf)|100000|100|None|
| [AirRaid-ramDeterministic-v4](https://gym.openai.com/envs/AirRaid-ramDeterministic-v4)|Box(128,)|Discrete(6)|(-inf, inf)|100000|100|None|
| [AirRaid-ramNoFrameskip-v0](https://gym.openai.com/envs/AirRaid-ramNoFrameskip-v0)|Box(128,)|Discrete(6)|(-inf, inf)|400000|100|None|
| [AirRaid-ramNoFrameskip-v4](https://gym.openai.com/envs/AirRaid-ramNoFrameskip-v4)|Box(128,)|Discrete(6)|(-inf, inf)|400000|100|None|
| [Alien-ram-v0](https://gym.openai.com/envs/Alien-ram-v0)|Box(128,)|Discrete(18)|(-inf, inf)|10000|100|None|
| [Alien-ram-v4](https://gym.openai.com/envs/Alien-ram-v4)|Box(128,)|Discrete(18)|(-inf, inf)|100000|100|None|
| [Alien-ramDeterministic-v0](https://gym.openai.com/envs/Alien-ramDeterministic-v0)|Box(128,)|Discrete(18)|(-inf, inf)|100000|100|None|
| [Alien-ramDeterministic-v4](https://gym.openai.com/envs/Alien-ramDeterministic-v4)|Box(128,)|Discrete(18)|(-inf, inf)|100000|100|None|
| [Alien-ramNoFrameskip-v0](https://gym.openai.com/envs/Alien-ramNoFrameskip-v0)|Box(128,)|Discrete(18)|(-inf, inf)|400000|100|None|
| [Alien-ramNoFrameskip-v4](https://gym.openai.com/envs/Alien-ramNoFrameskip-v4)|Box(128,)|Discrete(18)|(-inf, inf)|400000|100|None|
| [Amidar-ram-v0](https://gym.openai.com/envs/Amidar-ram-v0)|Box(128,)|Discrete(10)|(-inf, inf)|10000|100|None|
| [Amidar-ram-v4](https://gym.openai.com/envs/Amidar-ram-v4)|Box(128,)|Discrete(10)|(-inf, inf)|100000|100|None|
| [Amidar-ramDeterministic-v0](https://gym.openai.com/envs/Amidar-ramDeterministic-v0)|Box(128,)|Discrete(10)|(-inf, inf)|100000|100|None|
| [Amidar-ramDeterministic-v4](https://gym.openai.com/envs/Amidar-ramDeterministic-v4)|Box(128,)|Discrete(10)|(-inf, inf)|100000|100|None|
| [Amidar-ramNoFrameskip-v0](https://gym.openai.com/envs/Amidar-ramNoFrameskip-v0)|Box(128,)|Discrete(10)|(-inf, inf)|400000|100|None|
| [Amidar-ramNoFrameskip-v4](https://gym.openai.com/envs/Amidar-ramNoFrameskip-v4)|Box(128,)|Discrete(10)|(-inf, inf)|400000|100|None|
| [Assault-ram-v0](https://gym.openai.com/envs/Assault-ram-v0)|Box(128,)|Discrete(7)|(-inf, inf)|10000|100|None|
| [Assault-ram-v4](https://gym.openai.com/envs/Assault-ram-v4)|Box(128,)|Discrete(7)|(-inf, inf)|100000|100|None|
| [Assault-ramDeterministic-v0](https://gym.openai.com/envs/Assault-ramDeterministic-v0)|Box(128,)|Discrete(7)|(-inf, inf)|100000|100|None|
| [Assault-ramDeterministic-v4](https://gym.openai.com/envs/Assault-ramDeterministic-v4)|Box(128,)|Discrete(7)|(-inf, inf)|100000|100|None|
| [Assault-ramNoFrameskip-v0](https://gym.openai.com/envs/Assault-ramNoFrameskip-v0)|Box(128,)|Discrete(7)|(-inf, inf)|400000|100|None|
| [Assault-ramNoFrameskip-v4](https://gym.openai.com/envs/Assault-ramNoFrameskip-v4)|Box(128,)|Discrete(7)|(-inf, inf)|400000|100|None|
| [Asterix-ram-v0](https://gym.openai.com/envs/Asterix-ram-v0)|Box(128,)|Discrete(9)|(-inf, inf)|10000|100|None|
| [Asterix-ram-v4](https://gym.openai.com/envs/Asterix-ram-v4)|Box(128,)|Discrete(9)|(-inf, inf)|100000|100|None|
| [Asterix-ramDeterministic-v0](https://gym.openai.com/envs/Asterix-ramDeterministic-v0)|Box(128,)|Discrete(9)|(-inf, inf)|100000|100|None|
| [Asterix-ramDeterministic-v4](https://gym.openai.com/envs/Asterix-ramDeterministic-v4)|Box(128,)|Discrete(9)|(-inf, inf)|100000|100|None|
| [Asterix-ramNoFrameskip-v0](https://gym.openai.com/envs/Asterix-ramNoFrameskip-v0)|Box(128,)|Discrete(9)|(-inf, inf)|400000|100|None|
| [Asterix-ramNoFrameskip-v4](https://gym.openai.com/envs/Asterix-ramNoFrameskip-v4)|Box(128,)|Discrete(9)|(-inf, inf)|400000|100|None|
| [Asteroids-ram-v0](https://gym.openai.com/envs/Asteroids-ram-v0)|Box(128,)|Discrete(14)|(-inf, inf)|10000|100|None|
| [Asteroids-ram-v4](https://gym.openai.com/envs/Asteroids-ram-v4)|Box(128,)|Discrete(14)|(-inf, inf)|100000|100|None|
| [Asteroids-ramDeterministic-v0](https://gym.openai.com/envs/Asteroids-ramDeterministic-v0)|Box(128,)|Discrete(14)|(-inf, inf)|100000|100|None|
| [Asteroids-ramDeterministic-v4](https://gym.openai.com/envs/Asteroids-ramDeterministic-v4)|Box(128,)|Discrete(14)|(-inf, inf)|100000|100|None|
| [Asteroids-ramNoFrameskip-v0](https://gym.openai.com/envs/Asteroids-ramNoFrameskip-v0)|Box(128,)|Discrete(14)|(-inf, inf)|400000|100|None|
| [Asteroids-ramNoFrameskip-v4](https://gym.openai.com/envs/Asteroids-ramNoFrameskip-v4)|Box(128,)|Discrete(14)|(-inf, inf)|400000|100|None|
| [Atlantis-ram-v0](https://gym.openai.com/envs/Atlantis-ram-v0)|Box(128,)|Discrete(4)|(-inf, inf)|10000|100|None|
| [Atlantis-ram-v4](https://gym.openai.com/envs/Atlantis-ram-v4)|Box(128,)|Discrete(4)|(-inf, inf)|100000|100|None|
| [Atlantis-ramDeterministic-v0](https://gym.openai.com/envs/Atlantis-ramDeterministic-v0)|Box(128,)|Discrete(4)|(-inf, inf)|100000|100|None|
| [Atlantis-ramDeterministic-v4](https://gym.openai.com/envs/Atlantis-ramDeterministic-v4)|Box(128,)|Discrete(4)|(-inf, inf)|100000|100|None|
| [Atlantis-ramNoFrameskip-v0](https://gym.openai.com/envs/Atlantis-ramNoFrameskip-v0)|Box(128,)|Discrete(4)|(-inf, inf)|400000|100|None|
| [Atlantis-ramNoFrameskip-v4](https://gym.openai.com/envs/Atlantis-ramNoFrameskip-v4)|Box(128,)|Discrete(4)|(-inf, inf)|400000|100|None|
| [BankHeist-ram-v0](https://gym.openai.com/envs/BankHeist-ram-v0)|Box(128,)|Discrete(18)|(-inf, inf)|10000|100|None|
| [BankHeist-ram-v4](https://gym.openai.com/envs/BankHeist-ram-v4)|Box(128,)|Discrete(18)|(-inf, inf)|100000|100|None|
| [BankHeist-ramDeterministic-v0](https://gym.openai.com/envs/BankHeist-ramDeterministic-v0)|Box(128,)|Discrete(18)|(-inf, inf)|100000|100|None|
| [BankHeist-ramDeterministic-v4](https://gym.openai.com/envs/BankHeist-ramDeterministic-v4)|Box(128,)|Discrete(18)|(-inf, inf)|100000|100|None|
| [BankHeist-ramNoFrameskip-v0](https://gym.openai.com/envs/BankHeist-ramNoFrameskip-v0)|Box(128,)|Discrete(18)|(-inf, inf)|400000|100|None|
| [BankHeist-ramNoFrameskip-v4](https://gym.openai.com/envs/BankHeist-ramNoFrameskip-v4)|Box(128,)|Discrete(18)|(-inf, inf)|400000|100|None|
| [BattleZone-ram-v0](https://gym.openai.com/envs/BattleZone-ram-v0)|Box(128,)|Discrete(18)|(-inf, inf)|10000|100|None|
| [BattleZone-ram-v4](https://gym.openai.com/envs/BattleZone-ram-v4)|Box(128,)|Discrete(18)|(-inf, inf)|100000|100|None|
| [BattleZone-ramDeterministic-v0](https://gym.openai.com/envs/BattleZone-ramDeterministic-v0)|Box(128,)|Discrete(18)|(-inf, inf)|100000|100|None|
| [BattleZone-ramDeterministic-v4](https://gym.openai.com/envs/BattleZone-ramDeterministic-v4)|Box(128,)|Discrete(18)|(-inf, inf)|100000|100|None|
| [BattleZone-ramNoFrameskip-v0](https://gym.openai.com/envs/BattleZone-ramNoFrameskip-v0)|Box(128,)|Discrete(18)|(-inf, inf)|400000|100|None|
| [BattleZone-ramNoFrameskip-v4](https://gym.openai.com/envs/BattleZone-ramNoFrameskip-v4)|Box(128,)|Discrete(18)|(-inf, inf)|400000|100|None|
| [BeamRider-ram-v0](https://gym.openai.com/envs/BeamRider-ram-v0)|Box(128,)|Discrete(9)|(-inf, inf)|10000|100|None|
| [BeamRider-ram-v4](https://gym.openai.com/envs/BeamRider-ram-v4)|Box(128,)|Discrete(9)|(-inf, inf)|100000|100|None|
| [BeamRider-ramDeterministic-v0](https://gym.openai.com/envs/BeamRider-ramDeterministic-v0)|Box(128,)|Discrete(9)|(-inf, inf)|100000|100|None|
| [BeamRider-ramDeterministic-v4](https://gym.openai.com/envs/BeamRider-ramDeterministic-v4)|Box(128,)|Discrete(9)|(-inf, inf)|100000|100|None|
| [BeamRider-ramNoFrameskip-v0](https://gym.openai.com/envs/BeamRider-ramNoFrameskip-v0)|Box(128,)|Discrete(9)|(-inf, inf)|400000|100|None|
| [BeamRider-ramNoFrameskip-v4](https://gym.openai.com/envs/BeamRider-ramNoFrameskip-v4)|Box(128,)|Discrete(9)|(-inf, inf)|400000|100|None|
| [Berzerk-ram-v0](https://gym.openai.com/envs/Berzerk-ram-v0)|Box(128,)|Discrete(18)|(-inf, inf)|10000|100|None|
| [Berzerk-ram-v4](https://gym.openai.com/envs/Berzerk-ram-v4)|Box(128,)|Discrete(18)|(-inf, inf)|100000|100|None|
| [Berzerk-ramDeterministic-v0](https://gym.openai.com/envs/Berzerk-ramDeterministic-v0)|Box(128,)|Discrete(18)|(-inf, inf)|100000|100|None|
| [Berzerk-ramDeterministic-v4](https://gym.openai.com/envs/Berzerk-ramDeterministic-v4)|Box(128,)|Discrete(18)|(-inf, inf)|100000|100|None|
| [Berzerk-ramNoFrameskip-v0](https://gym.openai.com/envs/Berzerk-ramNoFrameskip-v0)|Box(128,)|Discrete(18)|(-inf, inf)|400000|100|None|
| [Berzerk-ramNoFrameskip-v4](https://gym.openai.com/envs/Berzerk-ramNoFrameskip-v4)|Box(128,)|Discrete(18)|(-inf, inf)|400000|100|None|
| [Bowling-ram-v0](https://gym.openai.com/envs/Bowling-ram-v0)|Box(128,)|Discrete(6)|(-inf, inf)|10000|100|None|
| [Bowling-ram-v4](https://gym.openai.com/envs/Bowling-ram-v4)|Box(128,)|Discrete(6)|(-inf, inf)|100000|100|None|
| [Bowling-ramDeterministic-v0](https://gym.openai.com/envs/Bowling-ramDeterministic-v0)|Box(128,)|Discrete(6)|(-inf, inf)|100000|100|None|
| [Bowling-ramDeterministic-v4](https://gym.openai.com/envs/Bowling-ramDeterministic-v4)|Box(128,)|Discrete(6)|(-inf, inf)|100000|100|None|
| [Bowling-ramNoFrameskip-v0](https://gym.openai.com/envs/Bowling-ramNoFrameskip-v0)|Box(128,)|Discrete(6)|(-inf, inf)|400000|100|None|
| [Bowling-ramNoFrameskip-v4](https://gym.openai.com/envs/Bowling-ramNoFrameskip-v4)|Box(128,)|Discrete(6)|(-inf, inf)|400000|100|None|
| [Boxing-ram-v0](https://gym.openai.com/envs/Boxing-ram-v0)|Box(128,)|Discrete(18)|(-inf, inf)|10000|100|None|
| [Boxing-ram-v4](https://gym.openai.com/envs/Boxing-ram-v4)|Box(128,)|Discrete(18)|(-inf, inf)|100000|100|None|
| [Boxing-ramDeterministic-v0](https://gym.openai.com/envs/Boxing-ramDeterministic-v0)|Box(128,)|Discrete(18)|(-inf, inf)|100000|100|None|
| [Boxing-ramDeterministic-v4](https://gym.openai.com/envs/Boxing-ramDeterministic-v4)|Box(128,)|Discrete(18)|(-inf, inf)|100000|100|None|
| [Boxing-ramNoFrameskip-v0](https://gym.openai.com/envs/Boxing-ramNoFrameskip-v0)|Box(128,)|Discrete(18)|(-inf, inf)|400000|100|None|
| [Boxing-ramNoFrameskip-v4](https://gym.openai.com/envs/Boxing-ramNoFrameskip-v4)|Box(128,)|Discrete(18)|(-inf, inf)|400000|100|None|
| [Breakout-ram-v0](https://gym.openai.com/envs/Breakout-ram-v0)|Box(128,)|Discrete(4)|(-inf, inf)|10000|100|None|
| [Breakout-ram-v4](https://gym.openai.com/envs/Breakout-ram-v4)|Box(128,)|Discrete(4)|(-inf, inf)|100000|100|None|
| [Breakout-ramDeterministic-v0](https://gym.openai.com/envs/Breakout-ramDeterministic-v0)|Box(128,)|Discrete(4)|(-inf, inf)|100000|100|None|
| [Breakout-ramDeterministic-v4](https://gym.openai.com/envs/Breakout-ramDeterministic-v4)|Box(128,)|Discrete(4)|(-inf, inf)|100000|100|None|
| [Breakout-ramNoFrameskip-v0](https://gym.openai.com/envs/Breakout-ramNoFrameskip-v0)|Box(128,)|Discrete(4)|(-inf, inf)|400000|100|None|
| [Breakout-ramNoFrameskip-v4](https://gym.openai.com/envs/Breakout-ramNoFrameskip-v4)|Box(128,)|Discrete(4)|(-inf, inf)|400000|100|None|
| [Carnival-ram-v0](https://gym.openai.com/envs/Carnival-ram-v0)|Box(128,)|Discrete(6)|(-inf, inf)|10000|100|None|
| [Carnival-ram-v4](https://gym.openai.com/envs/Carnival-ram-v4)|Box(128,)|Discrete(6)|(-inf, inf)|100000|100|None|
| [Carnival-ramDeterministic-v0](https://gym.openai.com/envs/Carnival-ramDeterministic-v0)|Box(128,)|Discrete(6)|(-inf, inf)|100000|100|None|
| [Carnival-ramDeterministic-v4](https://gym.openai.com/envs/Carnival-ramDeterministic-v4)|Box(128,)|Discrete(6)|(-inf, inf)|100000|100|None|
| [Carnival-ramNoFrameskip-v0](https://gym.openai.com/envs/Carnival-ramNoFrameskip-v0)|Box(128,)|Discrete(6)|(-inf, inf)|400000|100|None|
| [Carnival-ramNoFrameskip-v4](https://gym.openai.com/envs/Carnival-ramNoFrameskip-v4)|Box(128,)|Discrete(6)|(-inf, inf)|400000|100|None|
| [Centipede-ram-v0](https://gym.openai.com/envs/Centipede-ram-v0)|Box(128,)|Discrete(18)|(-inf, inf)|10000|100|None|
| [Centipede-ram-v4](https://gym.openai.com/envs/Centipede-ram-v4)|Box(128,)|Discrete(18)|(-inf, inf)|100000|100|None|
| [Centipede-ramDeterministic-v0](https://gym.openai.com/envs/Centipede-ramDeterministic-v0)|Box(128,)|Discrete(18)|(-inf, inf)|100000|100|None|
| [Centipede-ramDeterministic-v4](https://gym.openai.com/envs/Centipede-ramDeterministic-v4)|Box(128,)|Discrete(18)|(-inf, inf)|100000|100|None|
| [Centipede-ramNoFrameskip-v0](https://gym.openai.com/envs/Centipede-ramNoFrameskip-v0)|Box(128,)|Discrete(18)|(-inf, inf)|400000|100|None|
| [Centipede-ramNoFrameskip-v4](https://gym.openai.com/envs/Centipede-ramNoFrameskip-v4)|Box(128,)|Discrete(18)|(-inf, inf)|400000|100|None|
| [ChopperCommand-ram-v0](https://gym.openai.com/envs/ChopperCommand-ram-v0)|Box(128,)|Discrete(18)|(-inf, inf)|10000|100|None|
| [ChopperCommand-ram-v4](https://gym.openai.com/envs/ChopperCommand-ram-v4)|Box(128,)|Discrete(18)|(-inf, inf)|100000|100|None|
| [ChopperCommand-ramDeterministic-v0](https://gym.openai.com/envs/ChopperCommand-ramDeterministic-v0)|Box(128,)|Discrete(18)|(-inf, inf)|100000|100|None|
| [ChopperCommand-ramDeterministic-v4](https://gym.openai.com/envs/ChopperCommand-ramDeterministic-v4)|Box(128,)|Discrete(18)|(-inf, inf)|100000|100|None|
| [ChopperCommand-ramNoFrameskip-v0](https://gym.openai.com/envs/ChopperCommand-ramNoFrameskip-v0)|Box(128,)|Discrete(18)|(-inf, inf)|400000|100|None|
| [ChopperCommand-ramNoFrameskip-v4](https://gym.openai.com/envs/ChopperCommand-ramNoFrameskip-v4)|Box(128,)|Discrete(18)|(-inf, inf)|400000|100|None|
| [CrazyClimber-ram-v0](https://gym.openai.com/envs/CrazyClimber-ram-v0)|Box(128,)|Discrete(9)|(-inf, inf)|10000|100|None|
| [CrazyClimber-ram-v4](https://gym.openai.com/envs/CrazyClimber-ram-v4)|Box(128,)|Discrete(9)|(-inf, inf)|100000|100|None|
| [CrazyClimber-ramDeterministic-v0](https://gym.openai.com/envs/CrazyClimber-ramDeterministic-v0)|Box(128,)|Discrete(9)|(-inf, inf)|100000|100|None|
| [CrazyClimber-ramDeterministic-v4](https://gym.openai.com/envs/CrazyClimber-ramDeterministic-v4)|Box(128,)|Discrete(9)|(-inf, inf)|100000|100|None|
| [CrazyClimber-ramNoFrameskip-v0](https://gym.openai.com/envs/CrazyClimber-ramNoFrameskip-v0)|Box(128,)|Discrete(9)|(-inf, inf)|400000|100|None|
| [CrazyClimber-ramNoFrameskip-v4](https://gym.openai.com/envs/CrazyClimber-ramNoFrameskip-v4)|Box(128,)|Discrete(9)|(-inf, inf)|400000|100|None|
| [Defender-ram-v0](https://gym.openai.com/envs/Defender-ram-v0)|Box(128,)|Discrete(18)|(-inf, inf)|10000|100|None|
| [Defender-ram-v4](https://gym.openai.com/envs/Defender-ram-v4)|Box(128,)|Discrete(18)|(-inf, inf)|100000|100|None|
| [Defender-ramDeterministic-v0](https://gym.openai.com/envs/Defender-ramDeterministic-v0)|Box(128,)|Discrete(18)|(-inf, inf)|100000|100|None|
| [Defender-ramDeterministic-v4](https://gym.openai.com/envs/Defender-ramDeterministic-v4)|Box(128,)|Discrete(18)|(-inf, inf)|100000|100|None|
| [Defender-ramNoFrameskip-v0](https://gym.openai.com/envs/Defender-ramNoFrameskip-v0)|Box(128,)|Discrete(18)|(-inf, inf)|400000|100|None|
| [Defender-ramNoFrameskip-v4](https://gym.openai.com/envs/Defender-ramNoFrameskip-v4)|Box(128,)|Discrete(18)|(-inf, inf)|400000|100|None|
| [DemonAttack-ram-v0](https://gym.openai.com/envs/DemonAttack-ram-v0)|Box(128,)|Discrete(6)|(-inf, inf)|10000|100|None|
| [DemonAttack-ram-v4](https://gym.openai.com/envs/DemonAttack-ram-v4)|Box(128,)|Discrete(6)|(-inf, inf)|100000|100|None|
| [DemonAttack-ramDeterministic-v0](https://gym.openai.com/envs/DemonAttack-ramDeterministic-v0)|Box(128,)|Discrete(6)|(-inf, inf)|100000|100|None|
| [DemonAttack-ramDeterministic-v4](https://gym.openai.com/envs/DemonAttack-ramDeterministic-v4)|Box(128,)|Discrete(6)|(-inf, inf)|100000|100|None|
| [DemonAttack-ramNoFrameskip-v0](https://gym.openai.com/envs/DemonAttack-ramNoFrameskip-v0)|Box(128,)|Discrete(6)|(-inf, inf)|400000|100|None|
| [DemonAttack-ramNoFrameskip-v4](https://gym.openai.com/envs/DemonAttack-ramNoFrameskip-v4)|Box(128,)|Discrete(6)|(-inf, inf)|400000|100|None|
| [DoubleDunk-ram-v0](https://gym.openai.com/envs/DoubleDunk-ram-v0)|Box(128,)|Discrete(18)|(-inf, inf)|10000|100|None|
| [DoubleDunk-ram-v4](https://gym.openai.com/envs/DoubleDunk-ram-v4)|Box(128,)|Discrete(18)|(-inf, inf)|100000|100|None|
| [DoubleDunk-ramDeterministic-v0](https://gym.openai.com/envs/DoubleDunk-ramDeterministic-v0)|Box(128,)|Discrete(18)|(-inf, inf)|100000|100|None|
| [DoubleDunk-ramDeterministic-v4](https://gym.openai.com/envs/DoubleDunk-ramDeterministic-v4)|Box(128,)|Discrete(18)|(-inf, inf)|100000|100|None|
| [DoubleDunk-ramNoFrameskip-v0](https://gym.openai.com/envs/DoubleDunk-ramNoFrameskip-v0)|Box(128,)|Discrete(18)|(-inf, inf)|400000|100|None|
| [DoubleDunk-ramNoFrameskip-v4](https://gym.openai.com/envs/DoubleDunk-ramNoFrameskip-v4)|Box(128,)|Discrete(18)|(-inf, inf)|400000|100|None|
| [ElevatorAction-ram-v0](https://gym.openai.com/envs/ElevatorAction-ram-v0)|Box(128,)|Discrete(18)|(-inf, inf)|10000|100|None|
| [ElevatorAction-ram-v4](https://gym.openai.com/envs/ElevatorAction-ram-v4)|Box(128,)|Discrete(18)|(-inf, inf)|100000|100|None|
| [ElevatorAction-ramDeterministic-v0](https://gym.openai.com/envs/ElevatorAction-ramDeterministic-v0)|Box(128,)|Discrete(18)|(-inf, inf)|100000|100|None|
| [ElevatorAction-ramDeterministic-v4](https://gym.openai.com/envs/ElevatorAction-ramDeterministic-v4)|Box(128,)|Discrete(18)|(-inf, inf)|100000|100|None|
| [ElevatorAction-ramNoFrameskip-v0](https://gym.openai.com/envs/ElevatorAction-ramNoFrameskip-v0)|Box(128,)|Discrete(18)|(-inf, inf)|400000|100|None|
| [ElevatorAction-ramNoFrameskip-v4](https://gym.openai.com/envs/ElevatorAction-ramNoFrameskip-v4)|Box(128,)|Discrete(18)|(-inf, inf)|400000|100|None|
| [Enduro-ram-v0](https://gym.openai.com/envs/Enduro-ram-v0)|Box(128,)|Discrete(9)|(-inf, inf)|10000|100|None|
| [Enduro-ram-v4](https://gym.openai.com/envs/Enduro-ram-v4)|Box(128,)|Discrete(9)|(-inf, inf)|100000|100|None|
| [Enduro-ramDeterministic-v0](https://gym.openai.com/envs/Enduro-ramDeterministic-v0)|Box(128,)|Discrete(9)|(-inf, inf)|100000|100|None|
| [Enduro-ramDeterministic-v4](https://gym.openai.com/envs/Enduro-ramDeterministic-v4)|Box(128,)|Discrete(9)|(-inf, inf)|100000|100|None|
| [Enduro-ramNoFrameskip-v0](https://gym.openai.com/envs/Enduro-ramNoFrameskip-v0)|Box(128,)|Discrete(9)|(-inf, inf)|400000|100|None|
| [Enduro-ramNoFrameskip-v4](https://gym.openai.com/envs/Enduro-ramNoFrameskip-v4)|Box(128,)|Discrete(9)|(-inf, inf)|400000|100|None|
| [FishingDerby-ram-v0](https://gym.openai.com/envs/FishingDerby-ram-v0)|Box(128,)|Discrete(18)|(-inf, inf)|10000|100|None|
| [FishingDerby-ram-v4](https://gym.openai.com/envs/FishingDerby-ram-v4)|Box(128,)|Discrete(18)|(-inf, inf)|100000|100|None|
| [FishingDerby-ramDeterministic-v0](https://gym.openai.com/envs/FishingDerby-ramDeterministic-v0)|Box(128,)|Discrete(18)|(-inf, inf)|100000|100|None|
| [FishingDerby-ramDeterministic-v4](https://gym.openai.com/envs/FishingDerby-ramDeterministic-v4)|Box(128,)|Discrete(18)|(-inf, inf)|100000|100|None|
| [FishingDerby-ramNoFrameskip-v0](https://gym.openai.com/envs/FishingDerby-ramNoFrameskip-v0)|Box(128,)|Discrete(18)|(-inf, inf)|400000|100|None|
| [FishingDerby-ramNoFrameskip-v4](https://gym.openai.com/envs/FishingDerby-ramNoFrameskip-v4)|Box(128,)|Discrete(18)|(-inf, inf)|400000|100|None|
| [Freeway-ram-v0](https://gym.openai.com/envs/Freeway-ram-v0)|Box(128,)|Discrete(3)|(-inf, inf)|10000|100|None|
| [Freeway-ram-v4](https://gym.openai.com/envs/Freeway-ram-v4)|Box(128,)|Discrete(3)|(-inf, inf)|100000|100|None|
| [Freeway-ramDeterministic-v0](https://gym.openai.com/envs/Freeway-ramDeterministic-v0)|Box(128,)|Discrete(3)|(-inf, inf)|100000|100|None|
| [Freeway-ramDeterministic-v4](https://gym.openai.com/envs/Freeway-ramDeterministic-v4)|Box(128,)|Discrete(3)|(-inf, inf)|100000|100|None|
| [Freeway-ramNoFrameskip-v0](https://gym.openai.com/envs/Freeway-ramNoFrameskip-v0)|Box(128,)|Discrete(3)|(-inf, inf)|400000|100|None|
| [Freeway-ramNoFrameskip-v4](https://gym.openai.com/envs/Freeway-ramNoFrameskip-v4)|Box(128,)|Discrete(3)|(-inf, inf)|400000|100|None|
| [Frostbite-ram-v0](https://gym.openai.com/envs/Frostbite-ram-v0)|Box(128,)|Discrete(18)|(-inf, inf)|10000|100|None|
| [Frostbite-ram-v4](https://gym.openai.com/envs/Frostbite-ram-v4)|Box(128,)|Discrete(18)|(-inf, inf)|100000|100|None|
| [Frostbite-ramDeterministic-v0](https://gym.openai.com/envs/Frostbite-ramDeterministic-v0)|Box(128,)|Discrete(18)|(-inf, inf)|100000|100|None|
| [Frostbite-ramDeterministic-v4](https://gym.openai.com/envs/Frostbite-ramDeterministic-v4)|Box(128,)|Discrete(18)|(-inf, inf)|100000|100|None|
| [Frostbite-ramNoFrameskip-v0](https://gym.openai.com/envs/Frostbite-ramNoFrameskip-v0)|Box(128,)|Discrete(18)|(-inf, inf)|400000|100|None|
| [Frostbite-ramNoFrameskip-v4](https://gym.openai.com/envs/Frostbite-ramNoFrameskip-v4)|Box(128,)|Discrete(18)|(-inf, inf)|400000|100|None|
| [Gopher-ram-v0](https://gym.openai.com/envs/Gopher-ram-v0)|Box(128,)|Discrete(8)|(-inf, inf)|10000|100|None|
| [Gopher-ram-v4](https://gym.openai.com/envs/Gopher-ram-v4)|Box(128,)|Discrete(8)|(-inf, inf)|100000|100|None|
| [Gopher-ramDeterministic-v0](https://gym.openai.com/envs/Gopher-ramDeterministic-v0)|Box(128,)|Discrete(8)|(-inf, inf)|100000|100|None|
| [Gopher-ramDeterministic-v4](https://gym.openai.com/envs/Gopher-ramDeterministic-v4)|Box(128,)|Discrete(8)|(-inf, inf)|100000|100|None|
| [Gopher-ramNoFrameskip-v0](https://gym.openai.com/envs/Gopher-ramNoFrameskip-v0)|Box(128,)|Discrete(8)|(-inf, inf)|400000|100|None|
| [Gopher-ramNoFrameskip-v4](https://gym.openai.com/envs/Gopher-ramNoFrameskip-v4)|Box(128,)|Discrete(8)|(-inf, inf)|400000|100|None|
| [Gravitar-ram-v0](https://gym.openai.com/envs/Gravitar-ram-v0)|Box(128,)|Discrete(18)|(-inf, inf)|10000|100|None|
| [Gravitar-ram-v4](https://gym.openai.com/envs/Gravitar-ram-v4)|Box(128,)|Discrete(18)|(-inf, inf)|100000|100|None|
| [Gravitar-ramDeterministic-v0](https://gym.openai.com/envs/Gravitar-ramDeterministic-v0)|Box(128,)|Discrete(18)|(-inf, inf)|100000|100|None|
| [Gravitar-ramDeterministic-v4](https://gym.openai.com/envs/Gravitar-ramDeterministic-v4)|Box(128,)|Discrete(18)|(-inf, inf)|100000|100|None|
| [Gravitar-ramNoFrameskip-v0](https://gym.openai.com/envs/Gravitar-ramNoFrameskip-v0)|Box(128,)|Discrete(18)|(-inf, inf)|400000|100|None|
| [Gravitar-ramNoFrameskip-v4](https://gym.openai.com/envs/Gravitar-ramNoFrameskip-v4)|Box(128,)|Discrete(18)|(-inf, inf)|400000|100|None|
| [Hero-ram-v0](https://gym.openai.com/envs/Hero-ram-v0)|Box(128,)|Discrete(18)|(-inf, inf)|10000|100|None|
| [Hero-ram-v4](https://gym.openai.com/envs/Hero-ram-v4)|Box(128,)|Discrete(18)|(-inf, inf)|100000|100|None|
| [Hero-ramDeterministic-v0](https://gym.openai.com/envs/Hero-ramDeterministic-v0)|Box(128,)|Discrete(18)|(-inf, inf)|100000|100|None|
| [Hero-ramDeterministic-v4](https://gym.openai.com/envs/Hero-ramDeterministic-v4)|Box(128,)|Discrete(18)|(-inf, inf)|100000|100|None|
| [Hero-ramNoFrameskip-v0](https://gym.openai.com/envs/Hero-ramNoFrameskip-v0)|Box(128,)|Discrete(18)|(-inf, inf)|400000|100|None|
| [Hero-ramNoFrameskip-v4](https://gym.openai.com/envs/Hero-ramNoFrameskip-v4)|Box(128,)|Discrete(18)|(-inf, inf)|400000|100|None|
| [IceHockey-ram-v0](https://gym.openai.com/envs/IceHockey-ram-v0)|Box(128,)|Discrete(18)|(-inf, inf)|10000|100|None|
| [IceHockey-ram-v4](https://gym.openai.com/envs/IceHockey-ram-v4)|Box(128,)|Discrete(18)|(-inf, inf)|100000|100|None|
| [IceHockey-ramDeterministic-v0](https://gym.openai.com/envs/IceHockey-ramDeterministic-v0)|Box(128,)|Discrete(18)|(-inf, inf)|100000|100|None|
| [IceHockey-ramDeterministic-v4](https://gym.openai.com/envs/IceHockey-ramDeterministic-v4)|Box(128,)|Discrete(18)|(-inf, inf)|100000|100|None|
| [IceHockey-ramNoFrameskip-v0](https://gym.openai.com/envs/IceHockey-ramNoFrameskip-v0)|Box(128,)|Discrete(18)|(-inf, inf)|400000|100|None|
| [IceHockey-ramNoFrameskip-v4](https://gym.openai.com/envs/IceHockey-ramNoFrameskip-v4)|Box(128,)|Discrete(18)|(-inf, inf)|400000|100|None|
| [Jamesbond-ram-v0](https://gym.openai.com/envs/Jamesbond-ram-v0)|Box(128,)|Discrete(18)|(-inf, inf)|10000|100|None|
| [Jamesbond-ram-v4](https://gym.openai.com/envs/Jamesbond-ram-v4)|Box(128,)|Discrete(18)|(-inf, inf)|100000|100|None|
| [Jamesbond-ramDeterministic-v0](https://gym.openai.com/envs/Jamesbond-ramDeterministic-v0)|Box(128,)|Discrete(18)|(-inf, inf)|100000|100|None|
| [Jamesbond-ramDeterministic-v4](https://gym.openai.com/envs/Jamesbond-ramDeterministic-v4)|Box(128,)|Discrete(18)|(-inf, inf)|100000|100|None|
| [Jamesbond-ramNoFrameskip-v0](https://gym.openai.com/envs/Jamesbond-ramNoFrameskip-v0)|Box(128,)|Discrete(18)|(-inf, inf)|400000|100|None|
| [Jamesbond-ramNoFrameskip-v4](https://gym.openai.com/envs/Jamesbond-ramNoFrameskip-v4)|Box(128,)|Discrete(18)|(-inf, inf)|400000|100|None|
| [JourneyEscape-ram-v0](https://gym.openai.com/envs/JourneyEscape-ram-v0)|Box(128,)|Discrete(16)|(-inf, inf)|10000|100|None|
| [JourneyEscape-ram-v4](https://gym.openai.com/envs/JourneyEscape-ram-v4)|Box(128,)|Discrete(16)|(-inf, inf)|100000|100|None|
| [JourneyEscape-ramDeterministic-v0](https://gym.openai.com/envs/JourneyEscape-ramDeterministic-v0)|Box(128,)|Discrete(16)|(-inf, inf)|100000|100|None|
| [JourneyEscape-ramDeterministic-v4](https://gym.openai.com/envs/JourneyEscape-ramDeterministic-v4)|Box(128,)|Discrete(16)|(-inf, inf)|100000|100|None|
| [JourneyEscape-ramNoFrameskip-v0](https://gym.openai.com/envs/JourneyEscape-ramNoFrameskip-v0)|Box(128,)|Discrete(16)|(-inf, inf)|400000|100|None|
| [JourneyEscape-ramNoFrameskip-v4](https://gym.openai.com/envs/JourneyEscape-ramNoFrameskip-v4)|Box(128,)|Discrete(16)|(-inf, inf)|400000|100|None|
| [Kangaroo-ram-v0](https://gym.openai.com/envs/Kangaroo-ram-v0)|Box(128,)|Discrete(18)|(-inf, inf)|10000|100|None|
| [Kangaroo-ram-v4](https://gym.openai.com/envs/Kangaroo-ram-v4)|Box(128,)|Discrete(18)|(-inf, inf)|100000|100|None|
| [Kangaroo-ramDeterministic-v0](https://gym.openai.com/envs/Kangaroo-ramDeterministic-v0)|Box(128,)|Discrete(18)|(-inf, inf)|100000|100|None|
| [Kangaroo-ramDeterministic-v4](https://gym.openai.com/envs/Kangaroo-ramDeterministic-v4)|Box(128,)|Discrete(18)|(-inf, inf)|100000|100|None|
| [Kangaroo-ramNoFrameskip-v0](https://gym.openai.com/envs/Kangaroo-ramNoFrameskip-v0)|Box(128,)|Discrete(18)|(-inf, inf)|400000|100|None|
| [Kangaroo-ramNoFrameskip-v4](https://gym.openai.com/envs/Kangaroo-ramNoFrameskip-v4)|Box(128,)|Discrete(18)|(-inf, inf)|400000|100|None|
| [Krull-ram-v0](https://gym.openai.com/envs/Krull-ram-v0)|Box(128,)|Discrete(18)|(-inf, inf)|10000|100|None|
| [Krull-ram-v4](https://gym.openai.com/envs/Krull-ram-v4)|Box(128,)|Discrete(18)|(-inf, inf)|100000|100|None|
| [Krull-ramDeterministic-v0](https://gym.openai.com/envs/Krull-ramDeterministic-v0)|Box(128,)|Discrete(18)|(-inf, inf)|100000|100|None|
| [Krull-ramDeterministic-v4](https://gym.openai.com/envs/Krull-ramDeterministic-v4)|Box(128,)|Discrete(18)|(-inf, inf)|100000|100|None|
| [Krull-ramNoFrameskip-v0](https://gym.openai.com/envs/Krull-ramNoFrameskip-v0)|Box(128,)|Discrete(18)|(-inf, inf)|400000|100|None|
| [Krull-ramNoFrameskip-v4](https://gym.openai.com/envs/Krull-ramNoFrameskip-v4)|Box(128,)|Discrete(18)|(-inf, inf)|400000|100|None|
| [KungFuMaster-ram-v0](https://gym.openai.com/envs/KungFuMaster-ram-v0)|Box(128,)|Discrete(14)|(-inf, inf)|10000|100|None|
| [KungFuMaster-ram-v4](https://gym.openai.com/envs/KungFuMaster-ram-v4)|Box(128,)|Discrete(14)|(-inf, inf)|100000|100|None|
| [KungFuMaster-ramDeterministic-v0](https://gym.openai.com/envs/KungFuMaster-ramDeterministic-v0)|Box(128,)|Discrete(14)|(-inf, inf)|100000|100|None|
| [KungFuMaster-ramDeterministic-v4](https://gym.openai.com/envs/KungFuMaster-ramDeterministic-v4)|Box(128,)|Discrete(14)|(-inf, inf)|100000|100|None|
| [KungFuMaster-ramNoFrameskip-v0](https://gym.openai.com/envs/KungFuMaster-ramNoFrameskip-v0)|Box(128,)|Discrete(14)|(-inf, inf)|400000|100|None|
| [KungFuMaster-ramNoFrameskip-v4](https://gym.openai.com/envs/KungFuMaster-ramNoFrameskip-v4)|Box(128,)|Discrete(14)|(-inf, inf)|400000|100|None|
| [MontezumaRevenge-ram-v0](https://gym.openai.com/envs/MontezumaRevenge-ram-v0)|Box(128,)|Discrete(18)|(-inf, inf)|10000|100|None|
| [MontezumaRevenge-ram-v4](https://gym.openai.com/envs/MontezumaRevenge-ram-v4)|Box(128,)|Discrete(18)|(-inf, inf)|100000|100|None|
| [MontezumaRevenge-ramDeterministic-v0](https://gym.openai.com/envs/MontezumaRevenge-ramDeterministic-v0)|Box(128,)|Discrete(18)|(-inf, inf)|100000|100|None|
| [MontezumaRevenge-ramDeterministic-v4](https://gym.openai.com/envs/MontezumaRevenge-ramDeterministic-v4)|Box(128,)|Discrete(18)|(-inf, inf)|100000|100|None|
| [MontezumaRevenge-ramNoFrameskip-v0](https://gym.openai.com/envs/MontezumaRevenge-ramNoFrameskip-v0)|Box(128,)|Discrete(18)|(-inf, inf)|400000|100|None|
| [MontezumaRevenge-ramNoFrameskip-v4](https://gym.openai.com/envs/MontezumaRevenge-ramNoFrameskip-v4)|Box(128,)|Discrete(18)|(-inf, inf)|400000|100|None|
| [MsPacman-ram-v0](https://gym.openai.com/envs/MsPacman-ram-v0)|Box(128,)|Discrete(9)|(-inf, inf)|10000|100|None|
| [MsPacman-ram-v4](https://gym.openai.com/envs/MsPacman-ram-v4)|Box(128,)|Discrete(9)|(-inf, inf)|100000|100|None|
| [MsPacman-ramDeterministic-v0](https://gym.openai.com/envs/MsPacman-ramDeterministic-v0)|Box(128,)|Discrete(9)|(-inf, inf)|100000|100|None|
| [MsPacman-ramDeterministic-v4](https://gym.openai.com/envs/MsPacman-ramDeterministic-v4)|Box(128,)|Discrete(9)|(-inf, inf)|100000|100|None|
| [MsPacman-ramNoFrameskip-v0](https://gym.openai.com/envs/MsPacman-ramNoFrameskip-v0)|Box(128,)|Discrete(9)|(-inf, inf)|400000|100|None|
| [MsPacman-ramNoFrameskip-v4](https://gym.openai.com/envs/MsPacman-ramNoFrameskip-v4)|Box(128,)|Discrete(9)|(-inf, inf)|400000|100|None|
| [NameThisGame-ram-v0](https://gym.openai.com/envs/NameThisGame-ram-v0)|Box(128,)|Discrete(6)|(-inf, inf)|10000|100|None|
| [NameThisGame-ram-v4](https://gym.openai.com/envs/NameThisGame-ram-v4)|Box(128,)|Discrete(6)|(-inf, inf)|100000|100|None|
| [NameThisGame-ramDeterministic-v0](https://gym.openai.com/envs/NameThisGame-ramDeterministic-v0)|Box(128,)|Discrete(6)|(-inf, inf)|100000|100|None|
| [NameThisGame-ramDeterministic-v4](https://gym.openai.com/envs/NameThisGame-ramDeterministic-v4)|Box(128,)|Discrete(6)|(-inf, inf)|100000|100|None|
| [NameThisGame-ramNoFrameskip-v0](https://gym.openai.com/envs/NameThisGame-ramNoFrameskip-v0)|Box(128,)|Discrete(6)|(-inf, inf)|400000|100|None|
| [NameThisGame-ramNoFrameskip-v4](https://gym.openai.com/envs/NameThisGame-ramNoFrameskip-v4)|Box(128,)|Discrete(6)|(-inf, inf)|400000|100|None|
| [Phoenix-ram-v0](https://gym.openai.com/envs/Phoenix-ram-v0)|Box(128,)|Discrete(8)|(-inf, inf)|10000|100|None|
| [Phoenix-ram-v4](https://gym.openai.com/envs/Phoenix-ram-v4)|Box(128,)|Discrete(8)|(-inf, inf)|100000|100|None|
| [Phoenix-ramDeterministic-v0](https://gym.openai.com/envs/Phoenix-ramDeterministic-v0)|Box(128,)|Discrete(8)|(-inf, inf)|100000|100|None|
| [Phoenix-ramDeterministic-v4](https://gym.openai.com/envs/Phoenix-ramDeterministic-v4)|Box(128,)|Discrete(8)|(-inf, inf)|100000|100|None|
| [Phoenix-ramNoFrameskip-v0](https://gym.openai.com/envs/Phoenix-ramNoFrameskip-v0)|Box(128,)|Discrete(8)|(-inf, inf)|400000|100|None|
| [Phoenix-ramNoFrameskip-v4](https://gym.openai.com/envs/Phoenix-ramNoFrameskip-v4)|Box(128,)|Discrete(8)|(-inf, inf)|400000|100|None|
| [Pitfall-ram-v0](https://gym.openai.com/envs/Pitfall-ram-v0)|Box(128,)|Discrete(18)|(-inf, inf)|10000|100|None|
| [Pitfall-ram-v4](https://gym.openai.com/envs/Pitfall-ram-v4)|Box(128,)|Discrete(18)|(-inf, inf)|100000|100|None|
| [Pitfall-ramDeterministic-v0](https://gym.openai.com/envs/Pitfall-ramDeterministic-v0)|Box(128,)|Discrete(18)|(-inf, inf)|100000|100|None|
| [Pitfall-ramDeterministic-v4](https://gym.openai.com/envs/Pitfall-ramDeterministic-v4)|Box(128,)|Discrete(18)|(-inf, inf)|100000|100|None|
| [Pitfall-ramNoFrameskip-v0](https://gym.openai.com/envs/Pitfall-ramNoFrameskip-v0)|Box(128,)|Discrete(18)|(-inf, inf)|400000|100|None|
| [Pitfall-ramNoFrameskip-v4](https://gym.openai.com/envs/Pitfall-ramNoFrameskip-v4)|Box(128,)|Discrete(18)|(-inf, inf)|400000|100|None|
| [Pong-ram-v0](https://gym.openai.com/envs/Pong-ram-v0)|Box(128,)|Discrete(6)|(-inf, inf)|10000|100|None|
| [Pong-ram-v4](https://gym.openai.com/envs/Pong-ram-v4)|Box(128,)|Discrete(6)|(-inf, inf)|100000|100|None|
| [Pong-ramDeterministic-v0](https://gym.openai.com/envs/Pong-ramDeterministic-v0)|Box(128,)|Discrete(6)|(-inf, inf)|100000|100|None|
| [Pong-ramDeterministic-v4](https://gym.openai.com/envs/Pong-ramDeterministic-v4)|Box(128,)|Discrete(6)|(-inf, inf)|100000|100|None|
| [Pong-ramNoFrameskip-v0](https://gym.openai.com/envs/Pong-ramNoFrameskip-v0)|Box(128,)|Discrete(6)|(-inf, inf)|400000|100|None|
| [Pong-ramNoFrameskip-v4](https://gym.openai.com/envs/Pong-ramNoFrameskip-v4)|Box(128,)|Discrete(6)|(-inf, inf)|400000|100|None|
| [Pooyan-ram-v0](https://gym.openai.com/envs/Pooyan-ram-v0)|Box(128,)|Discrete(6)|(-inf, inf)|10000|100|None|
| [Pooyan-ram-v4](https://gym.openai.com/envs/Pooyan-ram-v4)|Box(128,)|Discrete(6)|(-inf, inf)|100000|100|None|
| [Pooyan-ramDeterministic-v0](https://gym.openai.com/envs/Pooyan-ramDeterministic-v0)|Box(128,)|Discrete(6)|(-inf, inf)|100000|100|None|
| [Pooyan-ramDeterministic-v4](https://gym.openai.com/envs/Pooyan-ramDeterministic-v4)|Box(128,)|Discrete(6)|(-inf, inf)|100000|100|None|
| [Pooyan-ramNoFrameskip-v0](https://gym.openai.com/envs/Pooyan-ramNoFrameskip-v0)|Box(128,)|Discrete(6)|(-inf, inf)|400000|100|None|
| [Pooyan-ramNoFrameskip-v4](https://gym.openai.com/envs/Pooyan-ramNoFrameskip-v4)|Box(128,)|Discrete(6)|(-inf, inf)|400000|100|None|
| [PrivateEye-ram-v0](https://gym.openai.com/envs/PrivateEye-ram-v0)|Box(128,)|Discrete(18)|(-inf, inf)|10000|100|None|
| [PrivateEye-ram-v4](https://gym.openai.com/envs/PrivateEye-ram-v4)|Box(128,)|Discrete(18)|(-inf, inf)|100000|100|None|
| [PrivateEye-ramDeterministic-v0](https://gym.openai.com/envs/PrivateEye-ramDeterministic-v0)|Box(128,)|Discrete(18)|(-inf, inf)|100000|100|None|
| [PrivateEye-ramDeterministic-v4](https://gym.openai.com/envs/PrivateEye-ramDeterministic-v4)|Box(128,)|Discrete(18)|(-inf, inf)|100000|100|None|
| [PrivateEye-ramNoFrameskip-v0](https://gym.openai.com/envs/PrivateEye-ramNoFrameskip-v0)|Box(128,)|Discrete(18)|(-inf, inf)|400000|100|None|
| [PrivateEye-ramNoFrameskip-v4](https://gym.openai.com/envs/PrivateEye-ramNoFrameskip-v4)|Box(128,)|Discrete(18)|(-inf, inf)|400000|100|None|
| [Qbert-ram-v0](https://gym.openai.com/envs/Qbert-ram-v0)|Box(128,)|Discrete(6)|(-inf, inf)|10000|100|None|
| [Qbert-ram-v4](https://gym.openai.com/envs/Qbert-ram-v4)|Box(128,)|Discrete(6)|(-inf, inf)|100000|100|None|
| [Qbert-ramDeterministic-v0](https://gym.openai.com/envs/Qbert-ramDeterministic-v0)|Box(128,)|Discrete(6)|(-inf, inf)|100000|100|None|
| [Qbert-ramDeterministic-v4](https://gym.openai.com/envs/Qbert-ramDeterministic-v4)|Box(128,)|Discrete(6)|(-inf, inf)|100000|100|None|
| [Qbert-ramNoFrameskip-v0](https://gym.openai.com/envs/Qbert-ramNoFrameskip-v0)|Box(128,)|Discrete(6)|(-inf, inf)|400000|100|None|
| [Qbert-ramNoFrameskip-v4](https://gym.openai.com/envs/Qbert-ramNoFrameskip-v4)|Box(128,)|Discrete(6)|(-inf, inf)|400000|100|None|
| [Riverraid-ram-v0](https://gym.openai.com/envs/Riverraid-ram-v0)|Box(128,)|Discrete(18)|(-inf, inf)|10000|100|None|
| [Riverraid-ram-v4](https://gym.openai.com/envs/Riverraid-ram-v4)|Box(128,)|Discrete(18)|(-inf, inf)|100000|100|None|
| [Riverraid-ramDeterministic-v0](https://gym.openai.com/envs/Riverraid-ramDeterministic-v0)|Box(128,)|Discrete(18)|(-inf, inf)|100000|100|None|
| [Riverraid-ramDeterministic-v4](https://gym.openai.com/envs/Riverraid-ramDeterministic-v4)|Box(128,)|Discrete(18)|(-inf, inf)|100000|100|None|
| [Riverraid-ramNoFrameskip-v0](https://gym.openai.com/envs/Riverraid-ramNoFrameskip-v0)|Box(128,)|Discrete(18)|(-inf, inf)|400000|100|None|
| [Riverraid-ramNoFrameskip-v4](https://gym.openai.com/envs/Riverraid-ramNoFrameskip-v4)|Box(128,)|Discrete(18)|(-inf, inf)|400000|100|None|
| [RoadRunner-ram-v0](https://gym.openai.com/envs/RoadRunner-ram-v0)|Box(128,)|Discrete(18)|(-inf, inf)|10000|100|None|
| [RoadRunner-ram-v4](https://gym.openai.com/envs/RoadRunner-ram-v4)|Box(128,)|Discrete(18)|(-inf, inf)|100000|100|None|
| [RoadRunner-ramDeterministic-v0](https://gym.openai.com/envs/RoadRunner-ramDeterministic-v0)|Box(128,)|Discrete(18)|(-inf, inf)|100000|100|None|
| [RoadRunner-ramDeterministic-v4](https://gym.openai.com/envs/RoadRunner-ramDeterministic-v4)|Box(128,)|Discrete(18)|(-inf, inf)|100000|100|None|
| [RoadRunner-ramNoFrameskip-v0](https://gym.openai.com/envs/RoadRunner-ramNoFrameskip-v0)|Box(128,)|Discrete(18)|(-inf, inf)|400000|100|None|
| [RoadRunner-ramNoFrameskip-v4](https://gym.openai.com/envs/RoadRunner-ramNoFrameskip-v4)|Box(128,)|Discrete(18)|(-inf, inf)|400000|100|None|
| [Robotank-ram-v0](https://gym.openai.com/envs/Robotank-ram-v0)|Box(128,)|Discrete(18)|(-inf, inf)|10000|100|None|
| [Robotank-ram-v4](https://gym.openai.com/envs/Robotank-ram-v4)|Box(128,)|Discrete(18)|(-inf, inf)|100000|100|None|
| [Robotank-ramDeterministic-v0](https://gym.openai.com/envs/Robotank-ramDeterministic-v0)|Box(128,)|Discrete(18)|(-inf, inf)|100000|100|None|
| [Robotank-ramDeterministic-v4](https://gym.openai.com/envs/Robotank-ramDeterministic-v4)|Box(128,)|Discrete(18)|(-inf, inf)|100000|100|None|
| [Robotank-ramNoFrameskip-v0](https://gym.openai.com/envs/Robotank-ramNoFrameskip-v0)|Box(128,)|Discrete(18)|(-inf, inf)|400000|100|None|
| [Robotank-ramNoFrameskip-v4](https://gym.openai.com/envs/Robotank-ramNoFrameskip-v4)|Box(128,)|Discrete(18)|(-inf, inf)|400000|100|None|
| [Seaquest-ram-v0](https://gym.openai.com/envs/Seaquest-ram-v0)|Box(128,)|Discrete(18)|(-inf, inf)|10000|100|None|
| [Seaquest-ram-v4](https://gym.openai.com/envs/Seaquest-ram-v4)|Box(128,)|Discrete(18)|(-inf, inf)|100000|100|None|
| [Seaquest-ramDeterministic-v0](https://gym.openai.com/envs/Seaquest-ramDeterministic-v0)|Box(128,)|Discrete(18)|(-inf, inf)|100000|100|None|
| [Seaquest-ramDeterministic-v4](https://gym.openai.com/envs/Seaquest-ramDeterministic-v4)|Box(128,)|Discrete(18)|(-inf, inf)|100000|100|None|
| [Seaquest-ramNoFrameskip-v0](https://gym.openai.com/envs/Seaquest-ramNoFrameskip-v0)|Box(128,)|Discrete(18)|(-inf, inf)|400000|100|None|
| [Seaquest-ramNoFrameskip-v4](https://gym.openai.com/envs/Seaquest-ramNoFrameskip-v4)|Box(128,)|Discrete(18)|(-inf, inf)|400000|100|None|
| [Skiing-ram-v0](https://gym.openai.com/envs/Skiing-ram-v0)|Box(128,)|Discrete(3)|(-inf, inf)|10000|100|None|
| [Skiing-ram-v4](https://gym.openai.com/envs/Skiing-ram-v4)|Box(128,)|Discrete(3)|(-inf, inf)|100000|100|None|
| [Skiing-ramDeterministic-v0](https://gym.openai.com/envs/Skiing-ramDeterministic-v0)|Box(128,)|Discrete(3)|(-inf, inf)|100000|100|None|
| [Skiing-ramDeterministic-v4](https://gym.openai.com/envs/Skiing-ramDeterministic-v4)|Box(128,)|Discrete(3)|(-inf, inf)|100000|100|None|
| [Skiing-ramNoFrameskip-v0](https://gym.openai.com/envs/Skiing-ramNoFrameskip-v0)|Box(128,)|Discrete(3)|(-inf, inf)|400000|100|None|
| [Skiing-ramNoFrameskip-v4](https://gym.openai.com/envs/Skiing-ramNoFrameskip-v4)|Box(128,)|Discrete(3)|(-inf, inf)|400000|100|None|
| [Solaris-ram-v0](https://gym.openai.com/envs/Solaris-ram-v0)|Box(128,)|Discrete(18)|(-inf, inf)|10000|100|None|
| [Solaris-ram-v4](https://gym.openai.com/envs/Solaris-ram-v4)|Box(128,)|Discrete(18)|(-inf, inf)|100000|100|None|
| [Solaris-ramDeterministic-v0](https://gym.openai.com/envs/Solaris-ramDeterministic-v0)|Box(128,)|Discrete(18)|(-inf, inf)|100000|100|None|
| [Solaris-ramDeterministic-v4](https://gym.openai.com/envs/Solaris-ramDeterministic-v4)|Box(128,)|Discrete(18)|(-inf, inf)|100000|100|None|
| [Solaris-ramNoFrameskip-v0](https://gym.openai.com/envs/Solaris-ramNoFrameskip-v0)|Box(128,)|Discrete(18)|(-inf, inf)|400000|100|None|
| [Solaris-ramNoFrameskip-v4](https://gym.openai.com/envs/Solaris-ramNoFrameskip-v4)|Box(128,)|Discrete(18)|(-inf, inf)|400000|100|None|
| [SpaceInvaders-ram-v0](https://gym.openai.com/envs/SpaceInvaders-ram-v0)|Box(128,)|Discrete(6)|(-inf, inf)|10000|100|None|
| [SpaceInvaders-ram-v4](https://gym.openai.com/envs/SpaceInvaders-ram-v4)|Box(128,)|Discrete(6)|(-inf, inf)|100000|100|None|
| [SpaceInvaders-ramDeterministic-v0](https://gym.openai.com/envs/SpaceInvaders-ramDeterministic-v0)|Box(128,)|Discrete(6)|(-inf, inf)|100000|100|None|
| [SpaceInvaders-ramDeterministic-v4](https://gym.openai.com/envs/SpaceInvaders-ramDeterministic-v4)|Box(128,)|Discrete(6)|(-inf, inf)|100000|100|None|
| [SpaceInvaders-ramNoFrameskip-v0](https://gym.openai.com/envs/SpaceInvaders-ramNoFrameskip-v0)|Box(128,)|Discrete(6)|(-inf, inf)|300000|100|None|
| [SpaceInvaders-ramNoFrameskip-v4](https://gym.openai.com/envs/SpaceInvaders-ramNoFrameskip-v4)|Box(128,)|Discrete(6)|(-inf, inf)|300000|100|None|
| [StarGunner-ram-v0](https://gym.openai.com/envs/StarGunner-ram-v0)|Box(128,)|Discrete(18)|(-inf, inf)|10000|100|None|
| [StarGunner-ram-v4](https://gym.openai.com/envs/StarGunner-ram-v4)|Box(128,)|Discrete(18)|(-inf, inf)|100000|100|None|
| [StarGunner-ramDeterministic-v0](https://gym.openai.com/envs/StarGunner-ramDeterministic-v0)|Box(128,)|Discrete(18)|(-inf, inf)|100000|100|None|
| [StarGunner-ramDeterministic-v4](https://gym.openai.com/envs/StarGunner-ramDeterministic-v4)|Box(128,)|Discrete(18)|(-inf, inf)|100000|100|None|
| [StarGunner-ramNoFrameskip-v0](https://gym.openai.com/envs/StarGunner-ramNoFrameskip-v0)|Box(128,)|Discrete(18)|(-inf, inf)|400000|100|None|
| [StarGunner-ramNoFrameskip-v4](https://gym.openai.com/envs/StarGunner-ramNoFrameskip-v4)|Box(128,)|Discrete(18)|(-inf, inf)|400000|100|None|
| [Tennis-ram-v0](https://gym.openai.com/envs/Tennis-ram-v0)|Box(128,)|Discrete(18)|(-inf, inf)|10000|100|None|
| [Tennis-ram-v4](https://gym.openai.com/envs/Tennis-ram-v4)|Box(128,)|Discrete(18)|(-inf, inf)|100000|100|None|
| [Tennis-ramDeterministic-v0](https://gym.openai.com/envs/Tennis-ramDeterministic-v0)|Box(128,)|Discrete(18)|(-inf, inf)|100000|100|None|
| [Tennis-ramDeterministic-v4](https://gym.openai.com/envs/Tennis-ramDeterministic-v4)|Box(128,)|Discrete(18)|(-inf, inf)|100000|100|None|
| [Tennis-ramNoFrameskip-v0](https://gym.openai.com/envs/Tennis-ramNoFrameskip-v0)|Box(128,)|Discrete(18)|(-inf, inf)|400000|100|None|
| [Tennis-ramNoFrameskip-v4](https://gym.openai.com/envs/Tennis-ramNoFrameskip-v4)|Box(128,)|Discrete(18)|(-inf, inf)|400000|100|None|
| [TimePilot-ram-v0](https://gym.openai.com/envs/TimePilot-ram-v0)|Box(128,)|Discrete(10)|(-inf, inf)|10000|100|None|
| [TimePilot-ram-v4](https://gym.openai.com/envs/TimePilot-ram-v4)|Box(128,)|Discrete(10)|(-inf, inf)|100000|100|None|
| [TimePilot-ramDeterministic-v0](https://gym.openai.com/envs/TimePilot-ramDeterministic-v0)|Box(128,)|Discrete(10)|(-inf, inf)|100000|100|None|
| [TimePilot-ramDeterministic-v4](https://gym.openai.com/envs/TimePilot-ramDeterministic-v4)|Box(128,)|Discrete(10)|(-inf, inf)|100000|100|None|
| [TimePilot-ramNoFrameskip-v0](https://gym.openai.com/envs/TimePilot-ramNoFrameskip-v0)|Box(128,)|Discrete(10)|(-inf, inf)|400000|100|None|
| [TimePilot-ramNoFrameskip-v4](https://gym.openai.com/envs/TimePilot-ramNoFrameskip-v4)|Box(128,)|Discrete(10)|(-inf, inf)|400000|100|None|
| [Tutankham-ram-v0](https://gym.openai.com/envs/Tutankham-ram-v0)|Box(128,)|Discrete(8)|(-inf, inf)|10000|100|None|
| [Tutankham-ram-v4](https://gym.openai.com/envs/Tutankham-ram-v4)|Box(128,)|Discrete(8)|(-inf, inf)|100000|100|None|
| [Tutankham-ramDeterministic-v0](https://gym.openai.com/envs/Tutankham-ramDeterministic-v0)|Box(128,)|Discrete(8)|(-inf, inf)|100000|100|None|
| [Tutankham-ramDeterministic-v4](https://gym.openai.com/envs/Tutankham-ramDeterministic-v4)|Box(128,)|Discrete(8)|(-inf, inf)|100000|100|None|
| [Tutankham-ramNoFrameskip-v0](https://gym.openai.com/envs/Tutankham-ramNoFrameskip-v0)|Box(128,)|Discrete(8)|(-inf, inf)|400000|100|None|
| [Tutankham-ramNoFrameskip-v4](https://gym.openai.com/envs/Tutankham-ramNoFrameskip-v4)|Box(128,)|Discrete(8)|(-inf, inf)|400000|100|None|
| [UpNDown-ram-v0](https://gym.openai.com/envs/UpNDown-ram-v0)|Box(128,)|Discrete(6)|(-inf, inf)|10000|100|None|
| [UpNDown-ram-v4](https://gym.openai.com/envs/UpNDown-ram-v4)|Box(128,)|Discrete(6)|(-inf, inf)|100000|100|None|
| [UpNDown-ramDeterministic-v0](https://gym.openai.com/envs/UpNDown-ramDeterministic-v0)|Box(128,)|Discrete(6)|(-inf, inf)|100000|100|None|
| [UpNDown-ramDeterministic-v4](https://gym.openai.com/envs/UpNDown-ramDeterministic-v4)|Box(128,)|Discrete(6)|(-inf, inf)|100000|100|None|
| [UpNDown-ramNoFrameskip-v0](https://gym.openai.com/envs/UpNDown-ramNoFrameskip-v0)|Box(128,)|Discrete(6)|(-inf, inf)|400000|100|None|
| [UpNDown-ramNoFrameskip-v4](https://gym.openai.com/envs/UpNDown-ramNoFrameskip-v4)|Box(128,)|Discrete(6)|(-inf, inf)|400000|100|None|
| [Venture-ram-v0](https://gym.openai.com/envs/Venture-ram-v0)|Box(128,)|Discrete(18)|(-inf, inf)|10000|100|None|
| [Venture-ram-v4](https://gym.openai.com/envs/Venture-ram-v4)|Box(128,)|Discrete(18)|(-inf, inf)|100000|100|None|
| [Venture-ramDeterministic-v0](https://gym.openai.com/envs/Venture-ramDeterministic-v0)|Box(128,)|Discrete(18)|(-inf, inf)|100000|100|None|
| [Venture-ramDeterministic-v4](https://gym.openai.com/envs/Venture-ramDeterministic-v4)|Box(128,)|Discrete(18)|(-inf, inf)|100000|100|None|
| [Venture-ramNoFrameskip-v0](https://gym.openai.com/envs/Venture-ramNoFrameskip-v0)|Box(128,)|Discrete(18)|(-inf, inf)|400000|100|None|
| [Venture-ramNoFrameskip-v4](https://gym.openai.com/envs/Venture-ramNoFrameskip-v4)|Box(128,)|Discrete(18)|(-inf, inf)|400000|100|None|
| [VideoPinball-ram-v0](https://gym.openai.com/envs/VideoPinball-ram-v0)|Box(128,)|Discrete(9)|(-inf, inf)|10000|100|None|
| [VideoPinball-ram-v4](https://gym.openai.com/envs/VideoPinball-ram-v4)|Box(128,)|Discrete(9)|(-inf, inf)|100000|100|None|
| [VideoPinball-ramDeterministic-v0](https://gym.openai.com/envs/VideoPinball-ramDeterministic-v0)|Box(128,)|Discrete(9)|(-inf, inf)|100000|100|None|
| [VideoPinball-ramDeterministic-v4](https://gym.openai.com/envs/VideoPinball-ramDeterministic-v4)|Box(128,)|Discrete(9)|(-inf, inf)|100000|100|None|
| [VideoPinball-ramNoFrameskip-v0](https://gym.openai.com/envs/VideoPinball-ramNoFrameskip-v0)|Box(128,)|Discrete(9)|(-inf, inf)|400000|100|None|
| [VideoPinball-ramNoFrameskip-v4](https://gym.openai.com/envs/VideoPinball-ramNoFrameskip-v4)|Box(128,)|Discrete(9)|(-inf, inf)|400000|100|None|
| [WizardOfWor-ram-v0](https://gym.openai.com/envs/WizardOfWor-ram-v0)|Box(128,)|Discrete(10)|(-inf, inf)|10000|100|None|
| [WizardOfWor-ram-v4](https://gym.openai.com/envs/WizardOfWor-ram-v4)|Box(128,)|Discrete(10)|(-inf, inf)|100000|100|None|
| [WizardOfWor-ramDeterministic-v0](https://gym.openai.com/envs/WizardOfWor-ramDeterministic-v0)|Box(128,)|Discrete(10)|(-inf, inf)|100000|100|None|
| [WizardOfWor-ramDeterministic-v4](https://gym.openai.com/envs/WizardOfWor-ramDeterministic-v4)|Box(128,)|Discrete(10)|(-inf, inf)|100000|100|None|
| [WizardOfWor-ramNoFrameskip-v0](https://gym.openai.com/envs/WizardOfWor-ramNoFrameskip-v0)|Box(128,)|Discrete(10)|(-inf, inf)|400000|100|None|
| [WizardOfWor-ramNoFrameskip-v4](https://gym.openai.com/envs/WizardOfWor-ramNoFrameskip-v4)|Box(128,)|Discrete(10)|(-inf, inf)|400000|100|None|
| [YarsRevenge-ram-v0](https://gym.openai.com/envs/YarsRevenge-ram-v0)|Box(128,)|Discrete(18)|(-inf, inf)|10000|100|None|
| [YarsRevenge-ram-v4](https://gym.openai.com/envs/YarsRevenge-ram-v4)|Box(128,)|Discrete(18)|(-inf, inf)|100000|100|None|
| [YarsRevenge-ramDeterministic-v0](https://gym.openai.com/envs/YarsRevenge-ramDeterministic-v0)|Box(128,)|Discrete(18)|(-inf, inf)|100000|100|None|
| [YarsRevenge-ramDeterministic-v4](https://gym.openai.com/envs/YarsRevenge-ramDeterministic-v4)|Box(128,)|Discrete(18)|(-inf, inf)|100000|100|None|
| [YarsRevenge-ramNoFrameskip-v0](https://gym.openai.com/envs/YarsRevenge-ramNoFrameskip-v0)|Box(128,)|Discrete(18)|(-inf, inf)|400000|100|None|
| [YarsRevenge-ramNoFrameskip-v4](https://gym.openai.com/envs/YarsRevenge-ramNoFrameskip-v4)|Box(128,)|Discrete(18)|(-inf, inf)|400000|100|None|
| [Zaxxon-ram-v0](https://gym.openai.com/envs/Zaxxon-ram-v0)|Box(128,)|Discrete(18)|(-inf, inf)|10000|100|None|
| [Zaxxon-ram-v4](https://gym.openai.com/envs/Zaxxon-ram-v4)|Box(128,)|Discrete(18)|(-inf, inf)|100000|100|None|
| [Zaxxon-ramDeterministic-v0](https://gym.openai.com/envs/Zaxxon-ramDeterministic-v0)|Box(128,)|Discrete(18)|(-inf, inf)|100000|100|None|
| [Zaxxon-ramDeterministic-v4](https://gym.openai.com/envs/Zaxxon-ramDeterministic-v4)|Box(128,)|Discrete(18)|(-inf, inf)|100000|100|None|
| [Zaxxon-ramNoFrameskip-v0](https://gym.openai.com/envs/Zaxxon-ramNoFrameskip-v0)|Box(128,)|Discrete(18)|(-inf, inf)|400000|100|None|
| [Zaxxon-ramNoFrameskip-v4](https://gym.openai.com/envs/Zaxxon-ramNoFrameskip-v4)|Box(128,)|Discrete(18)|(-inf, inf)|400000|100|None|
| [Alien-v0](https://gym.openai.com/envs/Alien-v0)|Box(210, 160, 3)|Discrete(18)|(-inf, inf)|10000|100|None|
| [Alien-v4](https://gym.openai.com/envs/Alien-v4)|Box(210, 160, 3)|Discrete(18)|(-inf, inf)|100000|100|None|
| [AlienDeterministic-v0](https://gym.openai.com/envs/AlienDeterministic-v0)|Box(210, 160, 3)|Discrete(18)|(-inf, inf)|100000|100|None|
| [AlienDeterministic-v4](https://gym.openai.com/envs/AlienDeterministic-v4)|Box(210, 160, 3)|Discrete(18)|(-inf, inf)|100000|100|None|
| [AlienNoFrameskip-v0](https://gym.openai.com/envs/AlienNoFrameskip-v0)|Box(210, 160, 3)|Discrete(18)|(-inf, inf)|400000|100|None|
| [AlienNoFrameskip-v4](https://gym.openai.com/envs/AlienNoFrameskip-v4)|Box(210, 160, 3)|Discrete(18)|(-inf, inf)|400000|100|None|
| [Asterix-v0](https://gym.openai.com/envs/Asterix-v0)|Box(210, 160, 3)|Discrete(9)|(-inf, inf)|10000|100|None|
| [Asterix-v4](https://gym.openai.com/envs/Asterix-v4)|Box(210, 160, 3)|Discrete(9)|(-inf, inf)|100000|100|None|
| [AsterixDeterministic-v0](https://gym.openai.com/envs/AsterixDeterministic-v0)|Box(210, 160, 3)|Discrete(9)|(-inf, inf)|100000|100|None|
| [AsterixDeterministic-v4](https://gym.openai.com/envs/AsterixDeterministic-v4)|Box(210, 160, 3)|Discrete(9)|(-inf, inf)|100000|100|None|
| [AsterixNoFrameskip-v0](https://gym.openai.com/envs/AsterixNoFrameskip-v0)|Box(210, 160, 3)|Discrete(9)|(-inf, inf)|400000|100|None|
| [AsterixNoFrameskip-v4](https://gym.openai.com/envs/AsterixNoFrameskip-v4)|Box(210, 160, 3)|Discrete(9)|(-inf, inf)|400000|100|None|
| [Asteroids-v0](https://gym.openai.com/envs/Asteroids-v0)|Box(210, 160, 3)|Discrete(14)|(-inf, inf)|10000|100|None|
| [Asteroids-v4](https://gym.openai.com/envs/Asteroids-v4)|Box(210, 160, 3)|Discrete(14)|(-inf, inf)|100000|100|None|
| [AsteroidsDeterministic-v0](https://gym.openai.com/envs/AsteroidsDeterministic-v0)|Box(210, 160, 3)|Discrete(14)|(-inf, inf)|100000|100|None|
| [AsteroidsDeterministic-v4](https://gym.openai.com/envs/AsteroidsDeterministic-v4)|Box(210, 160, 3)|Discrete(14)|(-inf, inf)|100000|100|None|
| [AsteroidsNoFrameskip-v0](https://gym.openai.com/envs/AsteroidsNoFrameskip-v0)|Box(210, 160, 3)|Discrete(14)|(-inf, inf)|400000|100|None|
| [AsteroidsNoFrameskip-v4](https://gym.openai.com/envs/AsteroidsNoFrameskip-v4)|Box(210, 160, 3)|Discrete(14)|(-inf, inf)|400000|100|None|
| [Atlantis-v0](https://gym.openai.com/envs/Atlantis-v0)|Box(210, 160, 3)|Discrete(4)|(-inf, inf)|10000|100|None|
| [Atlantis-v4](https://gym.openai.com/envs/Atlantis-v4)|Box(210, 160, 3)|Discrete(4)|(-inf, inf)|100000|100|None|
| [AtlantisDeterministic-v0](https://gym.openai.com/envs/AtlantisDeterministic-v0)|Box(210, 160, 3)|Discrete(4)|(-inf, inf)|100000|100|None|
| [AtlantisDeterministic-v4](https://gym.openai.com/envs/AtlantisDeterministic-v4)|Box(210, 160, 3)|Discrete(4)|(-inf, inf)|100000|100|None|
| [AtlantisNoFrameskip-v0](https://gym.openai.com/envs/AtlantisNoFrameskip-v0)|Box(210, 160, 3)|Discrete(4)|(-inf, inf)|400000|100|None|
| [AtlantisNoFrameskip-v4](https://gym.openai.com/envs/AtlantisNoFrameskip-v4)|Box(210, 160, 3)|Discrete(4)|(-inf, inf)|400000|100|None|
| [BattleZone-v0](https://gym.openai.com/envs/BattleZone-v0)|Box(210, 160, 3)|Discrete(18)|(-inf, inf)|10000|100|None|
| [BattleZone-v4](https://gym.openai.com/envs/BattleZone-v4)|Box(210, 160, 3)|Discrete(18)|(-inf, inf)|100000|100|None|
| [BattleZoneDeterministic-v0](https://gym.openai.com/envs/BattleZoneDeterministic-v0)|Box(210, 160, 3)|Discrete(18)|(-inf, inf)|100000|100|None|
| [BattleZoneDeterministic-v4](https://gym.openai.com/envs/BattleZoneDeterministic-v4)|Box(210, 160, 3)|Discrete(18)|(-inf, inf)|100000|100|None|
| [BattleZoneNoFrameskip-v0](https://gym.openai.com/envs/BattleZoneNoFrameskip-v0)|Box(210, 160, 3)|Discrete(18)|(-inf, inf)|400000|100|None|
| [BattleZoneNoFrameskip-v4](https://gym.openai.com/envs/BattleZoneNoFrameskip-v4)|Box(210, 160, 3)|Discrete(18)|(-inf, inf)|400000|100|None|
| [BeamRider-v0](https://gym.openai.com/envs/BeamRider-v0)|Box(210, 160, 3)|Discrete(9)|(-inf, inf)|10000|100|None|
| [BeamRider-v4](https://gym.openai.com/envs/BeamRider-v4)|Box(210, 160, 3)|Discrete(9)|(-inf, inf)|100000|100|None|
| [BeamRiderDeterministic-v0](https://gym.openai.com/envs/BeamRiderDeterministic-v0)|Box(210, 160, 3)|Discrete(9)|(-inf, inf)|100000|100|None|
| [BeamRiderDeterministic-v4](https://gym.openai.com/envs/BeamRiderDeterministic-v4)|Box(210, 160, 3)|Discrete(9)|(-inf, inf)|100000|100|None|
| [BeamRiderNoFrameskip-v0](https://gym.openai.com/envs/BeamRiderNoFrameskip-v0)|Box(210, 160, 3)|Discrete(9)|(-inf, inf)|400000|100|None|
| [BeamRiderNoFrameskip-v4](https://gym.openai.com/envs/BeamRiderNoFrameskip-v4)|Box(210, 160, 3)|Discrete(9)|(-inf, inf)|400000|100|None|
| [Berzerk-v0](https://gym.openai.com/envs/Berzerk-v0)|Box(210, 160, 3)|Discrete(18)|(-inf, inf)|10000|100|None|
| [Berzerk-v4](https://gym.openai.com/envs/Berzerk-v4)|Box(210, 160, 3)|Discrete(18)|(-inf, inf)|100000|100|None|
| [BerzerkDeterministic-v0](https://gym.openai.com/envs/BerzerkDeterministic-v0)|Box(210, 160, 3)|Discrete(18)|(-inf, inf)|100000|100|None|
| [BerzerkDeterministic-v4](https://gym.openai.com/envs/BerzerkDeterministic-v4)|Box(210, 160, 3)|Discrete(18)|(-inf, inf)|100000|100|None|
| [BerzerkNoFrameskip-v0](https://gym.openai.com/envs/BerzerkNoFrameskip-v0)|Box(210, 160, 3)|Discrete(18)|(-inf, inf)|400000|100|None|
| [BerzerkNoFrameskip-v4](https://gym.openai.com/envs/BerzerkNoFrameskip-v4)|Box(210, 160, 3)|Discrete(18)|(-inf, inf)|400000|100|None|
| [Bowling-v0](https://gym.openai.com/envs/Bowling-v0)|Box(210, 160, 3)|Discrete(6)|(-inf, inf)|10000|100|None|
| [Bowling-v4](https://gym.openai.com/envs/Bowling-v4)|Box(210, 160, 3)|Discrete(6)|(-inf, inf)|100000|100|None|
| [BowlingDeterministic-v0](https://gym.openai.com/envs/BowlingDeterministic-v0)|Box(210, 160, 3)|Discrete(6)|(-inf, inf)|100000|100|None|
| [BowlingDeterministic-v4](https://gym.openai.com/envs/BowlingDeterministic-v4)|Box(210, 160, 3)|Discrete(6)|(-inf, inf)|100000|100|None|
| [BowlingNoFrameskip-v0](https://gym.openai.com/envs/BowlingNoFrameskip-v0)|Box(210, 160, 3)|Discrete(6)|(-inf, inf)|400000|100|None|
| [BowlingNoFrameskip-v4](https://gym.openai.com/envs/BowlingNoFrameskip-v4)|Box(210, 160, 3)|Discrete(6)|(-inf, inf)|400000|100|None|
| [Boxing-v0](https://gym.openai.com/envs/Boxing-v0)|Box(210, 160, 3)|Discrete(18)|(-inf, inf)|10000|100|None|
| [Boxing-v4](https://gym.openai.com/envs/Boxing-v4)|Box(210, 160, 3)|Discrete(18)|(-inf, inf)|100000|100|None|
| [BoxingDeterministic-v0](https://gym.openai.com/envs/BoxingDeterministic-v0)|Box(210, 160, 3)|Discrete(18)|(-inf, inf)|100000|100|None|
| [BoxingDeterministic-v4](https://gym.openai.com/envs/BoxingDeterministic-v4)|Box(210, 160, 3)|Discrete(18)|(-inf, inf)|100000|100|None|
| [BoxingNoFrameskip-v0](https://gym.openai.com/envs/BoxingNoFrameskip-v0)|Box(210, 160, 3)|Discrete(18)|(-inf, inf)|400000|100|None|
| [BoxingNoFrameskip-v4](https://gym.openai.com/envs/BoxingNoFrameskip-v4)|Box(210, 160, 3)|Discrete(18)|(-inf, inf)|400000|100|None|
| [Breakout-v0](https://gym.openai.com/envs/Breakout-v0)|Box(210, 160, 3)|Discrete(4)|(-inf, inf)|10000|100|None|
| [Breakout-v4](https://gym.openai.com/envs/Breakout-v4)|Box(210, 160, 3)|Discrete(4)|(-inf, inf)|100000|100|None|
| [BreakoutDeterministic-v0](https://gym.openai.com/envs/BreakoutDeterministic-v0)|Box(210, 160, 3)|Discrete(4)|(-inf, inf)|100000|100|None|
| [BreakoutDeterministic-v4](https://gym.openai.com/envs/BreakoutDeterministic-v4)|Box(210, 160, 3)|Discrete(4)|(-inf, inf)|100000|100|None|
| [BreakoutNoFrameskip-v0](https://gym.openai.com/envs/BreakoutNoFrameskip-v0)|Box(210, 160, 3)|Discrete(4)|(-inf, inf)|400000|100|None|
| [BreakoutNoFrameskip-v4](https://gym.openai.com/envs/BreakoutNoFrameskip-v4)|Box(210, 160, 3)|Discrete(4)|(-inf, inf)|400000|100|None|
| [ChopperCommand-v0](https://gym.openai.com/envs/ChopperCommand-v0)|Box(210, 160, 3)|Discrete(18)|(-inf, inf)|10000|100|None|
| [ChopperCommand-v4](https://gym.openai.com/envs/ChopperCommand-v4)|Box(210, 160, 3)|Discrete(18)|(-inf, inf)|100000|100|None|
| [ChopperCommandDeterministic-v0](https://gym.openai.com/envs/ChopperCommandDeterministic-v0)|Box(210, 160, 3)|Discrete(18)|(-inf, inf)|100000|100|None|
| [ChopperCommandDeterministic-v4](https://gym.openai.com/envs/ChopperCommandDeterministic-v4)|Box(210, 160, 3)|Discrete(18)|(-inf, inf)|100000|100|None|
| [ChopperCommandNoFrameskip-v0](https://gym.openai.com/envs/ChopperCommandNoFrameskip-v0)|Box(210, 160, 3)|Discrete(18)|(-inf, inf)|400000|100|None|
| [ChopperCommandNoFrameskip-v4](https://gym.openai.com/envs/ChopperCommandNoFrameskip-v4)|Box(210, 160, 3)|Discrete(18)|(-inf, inf)|400000|100|None|
| [CrazyClimber-v0](https://gym.openai.com/envs/CrazyClimber-v0)|Box(210, 160, 3)|Discrete(9)|(-inf, inf)|10000|100|None|
| [CrazyClimber-v4](https://gym.openai.com/envs/CrazyClimber-v4)|Box(210, 160, 3)|Discrete(9)|(-inf, inf)|100000|100|None|
| [CrazyClimberDeterministic-v0](https://gym.openai.com/envs/CrazyClimberDeterministic-v0)|Box(210, 160, 3)|Discrete(9)|(-inf, inf)|100000|100|None|
| [CrazyClimberDeterministic-v4](https://gym.openai.com/envs/CrazyClimberDeterministic-v4)|Box(210, 160, 3)|Discrete(9)|(-inf, inf)|100000|100|None|
| [CrazyClimberNoFrameskip-v0](https://gym.openai.com/envs/CrazyClimberNoFrameskip-v0)|Box(210, 160, 3)|Discrete(9)|(-inf, inf)|400000|100|None|
| [CrazyClimberNoFrameskip-v4](https://gym.openai.com/envs/CrazyClimberNoFrameskip-v4)|Box(210, 160, 3)|Discrete(9)|(-inf, inf)|400000|100|None|
| [Defender-v0](https://gym.openai.com/envs/Defender-v0)|Box(210, 160, 3)|Discrete(18)|(-inf, inf)|10000|100|None|
| [Defender-v4](https://gym.openai.com/envs/Defender-v4)|Box(210, 160, 3)|Discrete(18)|(-inf, inf)|100000|100|None|
| [DefenderDeterministic-v0](https://gym.openai.com/envs/DefenderDeterministic-v0)|Box(210, 160, 3)|Discrete(18)|(-inf, inf)|100000|100|None|
| [DefenderDeterministic-v4](https://gym.openai.com/envs/DefenderDeterministic-v4)|Box(210, 160, 3)|Discrete(18)|(-inf, inf)|100000|100|None|
| [DefenderNoFrameskip-v0](https://gym.openai.com/envs/DefenderNoFrameskip-v0)|Box(210, 160, 3)|Discrete(18)|(-inf, inf)|400000|100|None|
| [DefenderNoFrameskip-v4](https://gym.openai.com/envs/DefenderNoFrameskip-v4)|Box(210, 160, 3)|Discrete(18)|(-inf, inf)|400000|100|None|
| [DemonAttack-v0](https://gym.openai.com/envs/DemonAttack-v0)|Box(210, 160, 3)|Discrete(6)|(-inf, inf)|10000|100|None|
| [DemonAttack-v4](https://gym.openai.com/envs/DemonAttack-v4)|Box(210, 160, 3)|Discrete(6)|(-inf, inf)|100000|100|None|
| [DemonAttackDeterministic-v0](https://gym.openai.com/envs/DemonAttackDeterministic-v0)|Box(210, 160, 3)|Discrete(6)|(-inf, inf)|100000|100|None|
| [DemonAttackDeterministic-v4](https://gym.openai.com/envs/DemonAttackDeterministic-v4)|Box(210, 160, 3)|Discrete(6)|(-inf, inf)|100000|100|None|
| [DemonAttackNoFrameskip-v0](https://gym.openai.com/envs/DemonAttackNoFrameskip-v0)|Box(210, 160, 3)|Discrete(6)|(-inf, inf)|400000|100|None|
| [DemonAttackNoFrameskip-v4](https://gym.openai.com/envs/DemonAttackNoFrameskip-v4)|Box(210, 160, 3)|Discrete(6)|(-inf, inf)|400000|100|None|
| [ElevatorAction-v0](https://gym.openai.com/envs/ElevatorAction-v0)|Box(210, 160, 3)|Discrete(18)|(-inf, inf)|10000|100|None|
| [ElevatorAction-v4](https://gym.openai.com/envs/ElevatorAction-v4)|Box(210, 160, 3)|Discrete(18)|(-inf, inf)|100000|100|None|
| [ElevatorActionDeterministic-v0](https://gym.openai.com/envs/ElevatorActionDeterministic-v0)|Box(210, 160, 3)|Discrete(18)|(-inf, inf)|100000|100|None|
| [ElevatorActionDeterministic-v4](https://gym.openai.com/envs/ElevatorActionDeterministic-v4)|Box(210, 160, 3)|Discrete(18)|(-inf, inf)|100000|100|None|
| [ElevatorActionNoFrameskip-v0](https://gym.openai.com/envs/ElevatorActionNoFrameskip-v0)|Box(210, 160, 3)|Discrete(18)|(-inf, inf)|400000|100|None|
| [ElevatorActionNoFrameskip-v4](https://gym.openai.com/envs/ElevatorActionNoFrameskip-v4)|Box(210, 160, 3)|Discrete(18)|(-inf, inf)|400000|100|None|
| [Enduro-v0](https://gym.openai.com/envs/Enduro-v0)|Box(210, 160, 3)|Discrete(9)|(-inf, inf)|10000|100|None|
| [Enduro-v4](https://gym.openai.com/envs/Enduro-v4)|Box(210, 160, 3)|Discrete(9)|(-inf, inf)|100000|100|None|
| [EnduroDeterministic-v0](https://gym.openai.com/envs/EnduroDeterministic-v0)|Box(210, 160, 3)|Discrete(9)|(-inf, inf)|100000|100|None|
| [EnduroDeterministic-v4](https://gym.openai.com/envs/EnduroDeterministic-v4)|Box(210, 160, 3)|Discrete(9)|(-inf, inf)|100000|100|None|
| [EnduroNoFrameskip-v0](https://gym.openai.com/envs/EnduroNoFrameskip-v0)|Box(210, 160, 3)|Discrete(9)|(-inf, inf)|400000|100|None|
| [EnduroNoFrameskip-v4](https://gym.openai.com/envs/EnduroNoFrameskip-v4)|Box(210, 160, 3)|Discrete(9)|(-inf, inf)|400000|100|None|
| [FishingDerby-v0](https://gym.openai.com/envs/FishingDerby-v0)|Box(210, 160, 3)|Discrete(18)|(-inf, inf)|10000|100|None|
| [FishingDerby-v4](https://gym.openai.com/envs/FishingDerby-v4)|Box(210, 160, 3)|Discrete(18)|(-inf, inf)|100000|100|None|
| [FishingDerbyDeterministic-v0](https://gym.openai.com/envs/FishingDerbyDeterministic-v0)|Box(210, 160, 3)|Discrete(18)|(-inf, inf)|100000|100|None|
| [FishingDerbyDeterministic-v4](https://gym.openai.com/envs/FishingDerbyDeterministic-v4)|Box(210, 160, 3)|Discrete(18)|(-inf, inf)|100000|100|None|
| [FishingDerbyNoFrameskip-v0](https://gym.openai.com/envs/FishingDerbyNoFrameskip-v0)|Box(210, 160, 3)|Discrete(18)|(-inf, inf)|400000|100|None|
| [FishingDerbyNoFrameskip-v4](https://gym.openai.com/envs/FishingDerbyNoFrameskip-v4)|Box(210, 160, 3)|Discrete(18)|(-inf, inf)|400000|100|None|
| [Freeway-v0](https://gym.openai.com/envs/Freeway-v0)|Box(210, 160, 3)|Discrete(3)|(-inf, inf)|10000|100|None|
| [Freeway-v4](https://gym.openai.com/envs/Freeway-v4)|Box(210, 160, 3)|Discrete(3)|(-inf, inf)|100000|100|None|
| [FreewayDeterministic-v0](https://gym.openai.com/envs/FreewayDeterministic-v0)|Box(210, 160, 3)|Discrete(3)|(-inf, inf)|100000|100|None|
| [FreewayDeterministic-v4](https://gym.openai.com/envs/FreewayDeterministic-v4)|Box(210, 160, 3)|Discrete(3)|(-inf, inf)|100000|100|None|
| [FreewayNoFrameskip-v0](https://gym.openai.com/envs/FreewayNoFrameskip-v0)|Box(210, 160, 3)|Discrete(3)|(-inf, inf)|400000|100|None|
| [FreewayNoFrameskip-v4](https://gym.openai.com/envs/FreewayNoFrameskip-v4)|Box(210, 160, 3)|Discrete(3)|(-inf, inf)|400000|100|None|
| [Frostbite-v0](https://gym.openai.com/envs/Frostbite-v0)|Box(210, 160, 3)|Discrete(18)|(-inf, inf)|10000|100|None|
| [Frostbite-v4](https://gym.openai.com/envs/Frostbite-v4)|Box(210, 160, 3)|Discrete(18)|(-inf, inf)|100000|100|None|
| [FrostbiteDeterministic-v0](https://gym.openai.com/envs/FrostbiteDeterministic-v0)|Box(210, 160, 3)|Discrete(18)|(-inf, inf)|100000|100|None|
| [FrostbiteDeterministic-v4](https://gym.openai.com/envs/FrostbiteDeterministic-v4)|Box(210, 160, 3)|Discrete(18)|(-inf, inf)|100000|100|None|
| [FrostbiteNoFrameskip-v0](https://gym.openai.com/envs/FrostbiteNoFrameskip-v0)|Box(210, 160, 3)|Discrete(18)|(-inf, inf)|400000|100|None|
| [FrostbiteNoFrameskip-v4](https://gym.openai.com/envs/FrostbiteNoFrameskip-v4)|Box(210, 160, 3)|Discrete(18)|(-inf, inf)|400000|100|None|
| [Gravitar-v0](https://gym.openai.com/envs/Gravitar-v0)|Box(210, 160, 3)|Discrete(18)|(-inf, inf)|10000|100|None|
| [Gravitar-v4](https://gym.openai.com/envs/Gravitar-v4)|Box(210, 160, 3)|Discrete(18)|(-inf, inf)|100000|100|None|
| [GravitarDeterministic-v0](https://gym.openai.com/envs/GravitarDeterministic-v0)|Box(210, 160, 3)|Discrete(18)|(-inf, inf)|100000|100|None|
| [GravitarDeterministic-v4](https://gym.openai.com/envs/GravitarDeterministic-v4)|Box(210, 160, 3)|Discrete(18)|(-inf, inf)|100000|100|None|
| [GravitarNoFrameskip-v0](https://gym.openai.com/envs/GravitarNoFrameskip-v0)|Box(210, 160, 3)|Discrete(18)|(-inf, inf)|400000|100|None|
| [GravitarNoFrameskip-v4](https://gym.openai.com/envs/GravitarNoFrameskip-v4)|Box(210, 160, 3)|Discrete(18)|(-inf, inf)|400000|100|None|
| [Hero-v0](https://gym.openai.com/envs/Hero-v0)|Box(210, 160, 3)|Discrete(18)|(-inf, inf)|10000|100|None|
| [Hero-v4](https://gym.openai.com/envs/Hero-v4)|Box(210, 160, 3)|Discrete(18)|(-inf, inf)|100000|100|None|
| [HeroDeterministic-v0](https://gym.openai.com/envs/HeroDeterministic-v0)|Box(210, 160, 3)|Discrete(18)|(-inf, inf)|100000|100|None|
| [HeroDeterministic-v4](https://gym.openai.com/envs/HeroDeterministic-v4)|Box(210, 160, 3)|Discrete(18)|(-inf, inf)|100000|100|None|
| [HeroNoFrameskip-v0](https://gym.openai.com/envs/HeroNoFrameskip-v0)|Box(210, 160, 3)|Discrete(18)|(-inf, inf)|400000|100|None|
| [HeroNoFrameskip-v4](https://gym.openai.com/envs/HeroNoFrameskip-v4)|Box(210, 160, 3)|Discrete(18)|(-inf, inf)|400000|100|None|
| [IceHockey-v0](https://gym.openai.com/envs/IceHockey-v0)|Box(210, 160, 3)|Discrete(18)|(-inf, inf)|10000|100|None|
| [IceHockey-v4](https://gym.openai.com/envs/IceHockey-v4)|Box(210, 160, 3)|Discrete(18)|(-inf, inf)|100000|100|None|
| [IceHockeyDeterministic-v0](https://gym.openai.com/envs/IceHockeyDeterministic-v0)|Box(210, 160, 3)|Discrete(18)|(-inf, inf)|100000|100|None|
| [IceHockeyDeterministic-v4](https://gym.openai.com/envs/IceHockeyDeterministic-v4)|Box(210, 160, 3)|Discrete(18)|(-inf, inf)|100000|100|None|
| [IceHockeyNoFrameskip-v0](https://gym.openai.com/envs/IceHockeyNoFrameskip-v0)|Box(210, 160, 3)|Discrete(18)|(-inf, inf)|400000|100|None|
| [IceHockeyNoFrameskip-v4](https://gym.openai.com/envs/IceHockeyNoFrameskip-v4)|Box(210, 160, 3)|Discrete(18)|(-inf, inf)|400000|100|None|
| [Jamesbond-v0](https://gym.openai.com/envs/Jamesbond-v0)|Box(210, 160, 3)|Discrete(18)|(-inf, inf)|10000|100|None|
| [Jamesbond-v4](https://gym.openai.com/envs/Jamesbond-v4)|Box(210, 160, 3)|Discrete(18)|(-inf, inf)|100000|100|None|
| [JamesbondDeterministic-v0](https://gym.openai.com/envs/JamesbondDeterministic-v0)|Box(210, 160, 3)|Discrete(18)|(-inf, inf)|100000|100|None|
| [JamesbondDeterministic-v4](https://gym.openai.com/envs/JamesbondDeterministic-v4)|Box(210, 160, 3)|Discrete(18)|(-inf, inf)|100000|100|None|
| [JamesbondNoFrameskip-v0](https://gym.openai.com/envs/JamesbondNoFrameskip-v0)|Box(210, 160, 3)|Discrete(18)|(-inf, inf)|400000|100|None|
| [JamesbondNoFrameskip-v4](https://gym.openai.com/envs/JamesbondNoFrameskip-v4)|Box(210, 160, 3)|Discrete(18)|(-inf, inf)|400000|100|None|
| [Kangaroo-v0](https://gym.openai.com/envs/Kangaroo-v0)|Box(210, 160, 3)|Discrete(18)|(-inf, inf)|10000|100|None|
| [Kangaroo-v4](https://gym.openai.com/envs/Kangaroo-v4)|Box(210, 160, 3)|Discrete(18)|(-inf, inf)|100000|100|None|
| [KangarooDeterministic-v0](https://gym.openai.com/envs/KangarooDeterministic-v0)|Box(210, 160, 3)|Discrete(18)|(-inf, inf)|100000|100|None|
| [KangarooDeterministic-v4](https://gym.openai.com/envs/KangarooDeterministic-v4)|Box(210, 160, 3)|Discrete(18)|(-inf, inf)|100000|100|None|
| [KangarooNoFrameskip-v0](https://gym.openai.com/envs/KangarooNoFrameskip-v0)|Box(210, 160, 3)|Discrete(18)|(-inf, inf)|400000|100|None|
| [KangarooNoFrameskip-v4](https://gym.openai.com/envs/KangarooNoFrameskip-v4)|Box(210, 160, 3)|Discrete(18)|(-inf, inf)|400000|100|None|
| [Krull-v0](https://gym.openai.com/envs/Krull-v0)|Box(210, 160, 3)|Discrete(18)|(-inf, inf)|10000|100|None|
| [Krull-v4](https://gym.openai.com/envs/Krull-v4)|Box(210, 160, 3)|Discrete(18)|(-inf, inf)|100000|100|None|
| [KrullDeterministic-v0](https://gym.openai.com/envs/KrullDeterministic-v0)|Box(210, 160, 3)|Discrete(18)|(-inf, inf)|100000|100|None|
| [KrullDeterministic-v4](https://gym.openai.com/envs/KrullDeterministic-v4)|Box(210, 160, 3)|Discrete(18)|(-inf, inf)|100000|100|None|
| [KrullNoFrameskip-v0](https://gym.openai.com/envs/KrullNoFrameskip-v0)|Box(210, 160, 3)|Discrete(18)|(-inf, inf)|400000|100|None|
| [KrullNoFrameskip-v4](https://gym.openai.com/envs/KrullNoFrameskip-v4)|Box(210, 160, 3)|Discrete(18)|(-inf, inf)|400000|100|None|
| [KungFuMaster-v0](https://gym.openai.com/envs/KungFuMaster-v0)|Box(210, 160, 3)|Discrete(14)|(-inf, inf)|10000|100|None|
| [KungFuMaster-v4](https://gym.openai.com/envs/KungFuMaster-v4)|Box(210, 160, 3)|Discrete(14)|(-inf, inf)|100000|100|None|
| [KungFuMasterDeterministic-v0](https://gym.openai.com/envs/KungFuMasterDeterministic-v0)|Box(210, 160, 3)|Discrete(14)|(-inf, inf)|100000|100|None|
| [KungFuMasterDeterministic-v4](https://gym.openai.com/envs/KungFuMasterDeterministic-v4)|Box(210, 160, 3)|Discrete(14)|(-inf, inf)|100000|100|None|
| [KungFuMasterNoFrameskip-v0](https://gym.openai.com/envs/KungFuMasterNoFrameskip-v0)|Box(210, 160, 3)|Discrete(14)|(-inf, inf)|400000|100|None|
| [KungFuMasterNoFrameskip-v4](https://gym.openai.com/envs/KungFuMasterNoFrameskip-v4)|Box(210, 160, 3)|Discrete(14)|(-inf, inf)|400000|100|None|
| [MontezumaRevenge-v0](https://gym.openai.com/envs/MontezumaRevenge-v0)|Box(210, 160, 3)|Discrete(18)|(-inf, inf)|10000|100|None|
| [MontezumaRevenge-v4](https://gym.openai.com/envs/MontezumaRevenge-v4)|Box(210, 160, 3)|Discrete(18)|(-inf, inf)|100000|100|None|
| [MontezumaRevengeDeterministic-v0](https://gym.openai.com/envs/MontezumaRevengeDeterministic-v0)|Box(210, 160, 3)|Discrete(18)|(-inf, inf)|100000|100|None|
| [MontezumaRevengeDeterministic-v4](https://gym.openai.com/envs/MontezumaRevengeDeterministic-v4)|Box(210, 160, 3)|Discrete(18)|(-inf, inf)|100000|100|None|
| [MontezumaRevengeNoFrameskip-v0](https://gym.openai.com/envs/MontezumaRevengeNoFrameskip-v0)|Box(210, 160, 3)|Discrete(18)|(-inf, inf)|400000|100|None|
| [MontezumaRevengeNoFrameskip-v4](https://gym.openai.com/envs/MontezumaRevengeNoFrameskip-v4)|Box(210, 160, 3)|Discrete(18)|(-inf, inf)|400000|100|None|
| [MsPacman-v0](https://gym.openai.com/envs/MsPacman-v0)|Box(210, 160, 3)|Discrete(9)|(-inf, inf)|10000|100|None|
| [MsPacman-v4](https://gym.openai.com/envs/MsPacman-v4)|Box(210, 160, 3)|Discrete(9)|(-inf, inf)|100000|100|None|
| [MsPacmanDeterministic-v0](https://gym.openai.com/envs/MsPacmanDeterministic-v0)|Box(210, 160, 3)|Discrete(9)|(-inf, inf)|100000|100|None|
| [MsPacmanDeterministic-v4](https://gym.openai.com/envs/MsPacmanDeterministic-v4)|Box(210, 160, 3)|Discrete(9)|(-inf, inf)|100000|100|None|
| [MsPacmanNoFrameskip-v0](https://gym.openai.com/envs/MsPacmanNoFrameskip-v0)|Box(210, 160, 3)|Discrete(9)|(-inf, inf)|400000|100|None|
| [MsPacmanNoFrameskip-v4](https://gym.openai.com/envs/MsPacmanNoFrameskip-v4)|Box(210, 160, 3)|Discrete(9)|(-inf, inf)|400000|100|None|
| [NameThisGame-v0](https://gym.openai.com/envs/NameThisGame-v0)|Box(210, 160, 3)|Discrete(6)|(-inf, inf)|10000|100|None|
| [NameThisGame-v4](https://gym.openai.com/envs/NameThisGame-v4)|Box(210, 160, 3)|Discrete(6)|(-inf, inf)|100000|100|None|
| [NameThisGameDeterministic-v0](https://gym.openai.com/envs/NameThisGameDeterministic-v0)|Box(210, 160, 3)|Discrete(6)|(-inf, inf)|100000|100|None|
| [NameThisGameDeterministic-v4](https://gym.openai.com/envs/NameThisGameDeterministic-v4)|Box(210, 160, 3)|Discrete(6)|(-inf, inf)|100000|100|None|
| [NameThisGameNoFrameskip-v0](https://gym.openai.com/envs/NameThisGameNoFrameskip-v0)|Box(210, 160, 3)|Discrete(6)|(-inf, inf)|400000|100|None|
| [NameThisGameNoFrameskip-v4](https://gym.openai.com/envs/NameThisGameNoFrameskip-v4)|Box(210, 160, 3)|Discrete(6)|(-inf, inf)|400000|100|None|
| [Phoenix-v0](https://gym.openai.com/envs/Phoenix-v0)|Box(210, 160, 3)|Discrete(8)|(-inf, inf)|10000|100|None|
| [Phoenix-v4](https://gym.openai.com/envs/Phoenix-v4)|Box(210, 160, 3)|Discrete(8)|(-inf, inf)|100000|100|None|
| [PhoenixDeterministic-v0](https://gym.openai.com/envs/PhoenixDeterministic-v0)|Box(210, 160, 3)|Discrete(8)|(-inf, inf)|100000|100|None|
| [PhoenixDeterministic-v4](https://gym.openai.com/envs/PhoenixDeterministic-v4)|Box(210, 160, 3)|Discrete(8)|(-inf, inf)|100000|100|None|
| [PhoenixNoFrameskip-v0](https://gym.openai.com/envs/PhoenixNoFrameskip-v0)|Box(210, 160, 3)|Discrete(8)|(-inf, inf)|400000|100|None|
| [PhoenixNoFrameskip-v4](https://gym.openai.com/envs/PhoenixNoFrameskip-v4)|Box(210, 160, 3)|Discrete(8)|(-inf, inf)|400000|100|None|
| [Pitfall-v0](https://gym.openai.com/envs/Pitfall-v0)|Box(210, 160, 3)|Discrete(18)|(-inf, inf)|10000|100|None|
| [Pitfall-v4](https://gym.openai.com/envs/Pitfall-v4)|Box(210, 160, 3)|Discrete(18)|(-inf, inf)|100000|100|None|
| [PitfallDeterministic-v0](https://gym.openai.com/envs/PitfallDeterministic-v0)|Box(210, 160, 3)|Discrete(18)|(-inf, inf)|100000|100|None|
| [PitfallDeterministic-v4](https://gym.openai.com/envs/PitfallDeterministic-v4)|Box(210, 160, 3)|Discrete(18)|(-inf, inf)|100000|100|None|
| [PitfallNoFrameskip-v0](https://gym.openai.com/envs/PitfallNoFrameskip-v0)|Box(210, 160, 3)|Discrete(18)|(-inf, inf)|400000|100|None|
| [PitfallNoFrameskip-v4](https://gym.openai.com/envs/PitfallNoFrameskip-v4)|Box(210, 160, 3)|Discrete(18)|(-inf, inf)|400000|100|None|
| [Pong-v0](https://gym.openai.com/envs/Pong-v0)|Box(210, 160, 3)|Discrete(6)|(-inf, inf)|10000|100|None|
| [Pong-v4](https://gym.openai.com/envs/Pong-v4)|Box(210, 160, 3)|Discrete(6)|(-inf, inf)|100000|100|None|
| [PongDeterministic-v0](https://gym.openai.com/envs/PongDeterministic-v0)|Box(210, 160, 3)|Discrete(6)|(-inf, inf)|100000|100|None|
| [PongDeterministic-v4](https://gym.openai.com/envs/PongDeterministic-v4)|Box(210, 160, 3)|Discrete(6)|(-inf, inf)|100000|100|None|
| [PongNoFrameskip-v0](https://gym.openai.com/envs/PongNoFrameskip-v0)|Box(210, 160, 3)|Discrete(6)|(-inf, inf)|400000|100|None|
| [PongNoFrameskip-v4](https://gym.openai.com/envs/PongNoFrameskip-v4)|Box(210, 160, 3)|Discrete(6)|(-inf, inf)|400000|100|None|
| [PrivateEye-v0](https://gym.openai.com/envs/PrivateEye-v0)|Box(210, 160, 3)|Discrete(18)|(-inf, inf)|10000|100|None|
| [PrivateEye-v4](https://gym.openai.com/envs/PrivateEye-v4)|Box(210, 160, 3)|Discrete(18)|(-inf, inf)|100000|100|None|
| [PrivateEyeDeterministic-v0](https://gym.openai.com/envs/PrivateEyeDeterministic-v0)|Box(210, 160, 3)|Discrete(18)|(-inf, inf)|100000|100|None|
| [PrivateEyeDeterministic-v4](https://gym.openai.com/envs/PrivateEyeDeterministic-v4)|Box(210, 160, 3)|Discrete(18)|(-inf, inf)|100000|100|None|
| [PrivateEyeNoFrameskip-v0](https://gym.openai.com/envs/PrivateEyeNoFrameskip-v0)|Box(210, 160, 3)|Discrete(18)|(-inf, inf)|400000|100|None|
| [PrivateEyeNoFrameskip-v4](https://gym.openai.com/envs/PrivateEyeNoFrameskip-v4)|Box(210, 160, 3)|Discrete(18)|(-inf, inf)|400000|100|None|
| [Qbert-v0](https://gym.openai.com/envs/Qbert-v0)|Box(210, 160, 3)|Discrete(6)|(-inf, inf)|10000|100|None|
| [Qbert-v4](https://gym.openai.com/envs/Qbert-v4)|Box(210, 160, 3)|Discrete(6)|(-inf, inf)|100000|100|None|
| [QbertDeterministic-v0](https://gym.openai.com/envs/QbertDeterministic-v0)|Box(210, 160, 3)|Discrete(6)|(-inf, inf)|100000|100|None|
| [QbertDeterministic-v4](https://gym.openai.com/envs/QbertDeterministic-v4)|Box(210, 160, 3)|Discrete(6)|(-inf, inf)|100000|100|None|
| [QbertNoFrameskip-v0](https://gym.openai.com/envs/QbertNoFrameskip-v0)|Box(210, 160, 3)|Discrete(6)|(-inf, inf)|400000|100|None|
| [QbertNoFrameskip-v4](https://gym.openai.com/envs/QbertNoFrameskip-v4)|Box(210, 160, 3)|Discrete(6)|(-inf, inf)|400000|100|None|
| [Riverraid-v0](https://gym.openai.com/envs/Riverraid-v0)|Box(210, 160, 3)|Discrete(18)|(-inf, inf)|10000|100|None|
| [Riverraid-v4](https://gym.openai.com/envs/Riverraid-v4)|Box(210, 160, 3)|Discrete(18)|(-inf, inf)|100000|100|None|
| [RiverraidDeterministic-v0](https://gym.openai.com/envs/RiverraidDeterministic-v0)|Box(210, 160, 3)|Discrete(18)|(-inf, inf)|100000|100|None|
| [RiverraidDeterministic-v4](https://gym.openai.com/envs/RiverraidDeterministic-v4)|Box(210, 160, 3)|Discrete(18)|(-inf, inf)|100000|100|None|
| [RiverraidNoFrameskip-v0](https://gym.openai.com/envs/RiverraidNoFrameskip-v0)|Box(210, 160, 3)|Discrete(18)|(-inf, inf)|400000|100|None|
| [RiverraidNoFrameskip-v4](https://gym.openai.com/envs/RiverraidNoFrameskip-v4)|Box(210, 160, 3)|Discrete(18)|(-inf, inf)|400000|100|None|
| [RoadRunner-v0](https://gym.openai.com/envs/RoadRunner-v0)|Box(210, 160, 3)|Discrete(18)|(-inf, inf)|10000|100|None|
| [RoadRunner-v4](https://gym.openai.com/envs/RoadRunner-v4)|Box(210, 160, 3)|Discrete(18)|(-inf, inf)|100000|100|None|
| [RoadRunnerDeterministic-v0](https://gym.openai.com/envs/RoadRunnerDeterministic-v0)|Box(210, 160, 3)|Discrete(18)|(-inf, inf)|100000|100|None|
| [RoadRunnerDeterministic-v4](https://gym.openai.com/envs/RoadRunnerDeterministic-v4)|Box(210, 160, 3)|Discrete(18)|(-inf, inf)|100000|100|None|
| [RoadRunnerNoFrameskip-v0](https://gym.openai.com/envs/RoadRunnerNoFrameskip-v0)|Box(210, 160, 3)|Discrete(18)|(-inf, inf)|400000|100|None|
| [RoadRunnerNoFrameskip-v4](https://gym.openai.com/envs/RoadRunnerNoFrameskip-v4)|Box(210, 160, 3)|Discrete(18)|(-inf, inf)|400000|100|None|
| [Robotank-v0](https://gym.openai.com/envs/Robotank-v0)|Box(210, 160, 3)|Discrete(18)|(-inf, inf)|10000|100|None|
| [Robotank-v4](https://gym.openai.com/envs/Robotank-v4)|Box(210, 160, 3)|Discrete(18)|(-inf, inf)|100000|100|None|
| [RobotankDeterministic-v0](https://gym.openai.com/envs/RobotankDeterministic-v0)|Box(210, 160, 3)|Discrete(18)|(-inf, inf)|100000|100|None|
| [RobotankDeterministic-v4](https://gym.openai.com/envs/RobotankDeterministic-v4)|Box(210, 160, 3)|Discrete(18)|(-inf, inf)|100000|100|None|
| [RobotankNoFrameskip-v0](https://gym.openai.com/envs/RobotankNoFrameskip-v0)|Box(210, 160, 3)|Discrete(18)|(-inf, inf)|400000|100|None|
| [RobotankNoFrameskip-v4](https://gym.openai.com/envs/RobotankNoFrameskip-v4)|Box(210, 160, 3)|Discrete(18)|(-inf, inf)|400000|100|None|
| [Seaquest-v0](https://gym.openai.com/envs/Seaquest-v0)|Box(210, 160, 3)|Discrete(18)|(-inf, inf)|10000|100|None|
| [Seaquest-v4](https://gym.openai.com/envs/Seaquest-v4)|Box(210, 160, 3)|Discrete(18)|(-inf, inf)|100000|100|None|
| [SeaquestDeterministic-v0](https://gym.openai.com/envs/SeaquestDeterministic-v0)|Box(210, 160, 3)|Discrete(18)|(-inf, inf)|100000|100|None|
| [SeaquestDeterministic-v4](https://gym.openai.com/envs/SeaquestDeterministic-v4)|Box(210, 160, 3)|Discrete(18)|(-inf, inf)|100000|100|None|
| [SeaquestNoFrameskip-v0](https://gym.openai.com/envs/SeaquestNoFrameskip-v0)|Box(210, 160, 3)|Discrete(18)|(-inf, inf)|400000|100|None|
| [SeaquestNoFrameskip-v4](https://gym.openai.com/envs/SeaquestNoFrameskip-v4)|Box(210, 160, 3)|Discrete(18)|(-inf, inf)|400000|100|None|
| [Solaris-v0](https://gym.openai.com/envs/Solaris-v0)|Box(210, 160, 3)|Discrete(18)|(-inf, inf)|10000|100|None|
| [Solaris-v4](https://gym.openai.com/envs/Solaris-v4)|Box(210, 160, 3)|Discrete(18)|(-inf, inf)|100000|100|None|
| [SolarisDeterministic-v0](https://gym.openai.com/envs/SolarisDeterministic-v0)|Box(210, 160, 3)|Discrete(18)|(-inf, inf)|100000|100|None|
| [SolarisDeterministic-v4](https://gym.openai.com/envs/SolarisDeterministic-v4)|Box(210, 160, 3)|Discrete(18)|(-inf, inf)|100000|100|None|
| [SolarisNoFrameskip-v0](https://gym.openai.com/envs/SolarisNoFrameskip-v0)|Box(210, 160, 3)|Discrete(18)|(-inf, inf)|400000|100|None|
| [SolarisNoFrameskip-v4](https://gym.openai.com/envs/SolarisNoFrameskip-v4)|Box(210, 160, 3)|Discrete(18)|(-inf, inf)|400000|100|None|
| [SpaceInvaders-v0](https://gym.openai.com/envs/SpaceInvaders-v0)|Box(210, 160, 3)|Discrete(6)|(-inf, inf)|10000|100|None|
| [SpaceInvaders-v4](https://gym.openai.com/envs/SpaceInvaders-v4)|Box(210, 160, 3)|Discrete(6)|(-inf, inf)|100000|100|None|
| [SpaceInvadersDeterministic-v0](https://gym.openai.com/envs/SpaceInvadersDeterministic-v0)|Box(210, 160, 3)|Discrete(6)|(-inf, inf)|100000|100|None|
| [SpaceInvadersDeterministic-v4](https://gym.openai.com/envs/SpaceInvadersDeterministic-v4)|Box(210, 160, 3)|Discrete(6)|(-inf, inf)|100000|100|None|
| [SpaceInvadersNoFrameskip-v0](https://gym.openai.com/envs/SpaceInvadersNoFrameskip-v0)|Box(210, 160, 3)|Discrete(6)|(-inf, inf)|300000|100|None|
| [SpaceInvadersNoFrameskip-v4](https://gym.openai.com/envs/SpaceInvadersNoFrameskip-v4)|Box(210, 160, 3)|Discrete(6)|(-inf, inf)|300000|100|None|
| [StarGunner-v0](https://gym.openai.com/envs/StarGunner-v0)|Box(210, 160, 3)|Discrete(18)|(-inf, inf)|10000|100|None|
| [StarGunner-v4](https://gym.openai.com/envs/StarGunner-v4)|Box(210, 160, 3)|Discrete(18)|(-inf, inf)|100000|100|None|
| [StarGunnerDeterministic-v0](https://gym.openai.com/envs/StarGunnerDeterministic-v0)|Box(210, 160, 3)|Discrete(18)|(-inf, inf)|100000|100|None|
| [StarGunnerDeterministic-v4](https://gym.openai.com/envs/StarGunnerDeterministic-v4)|Box(210, 160, 3)|Discrete(18)|(-inf, inf)|100000|100|None|
| [StarGunnerNoFrameskip-v0](https://gym.openai.com/envs/StarGunnerNoFrameskip-v0)|Box(210, 160, 3)|Discrete(18)|(-inf, inf)|400000|100|None|
| [StarGunnerNoFrameskip-v4](https://gym.openai.com/envs/StarGunnerNoFrameskip-v4)|Box(210, 160, 3)|Discrete(18)|(-inf, inf)|400000|100|None|
| [TimePilot-v0](https://gym.openai.com/envs/TimePilot-v0)|Box(210, 160, 3)|Discrete(10)|(-inf, inf)|10000|100|None|
| [TimePilot-v4](https://gym.openai.com/envs/TimePilot-v4)|Box(210, 160, 3)|Discrete(10)|(-inf, inf)|100000|100|None|
| [TimePilotDeterministic-v0](https://gym.openai.com/envs/TimePilotDeterministic-v0)|Box(210, 160, 3)|Discrete(10)|(-inf, inf)|100000|100|None|
| [TimePilotDeterministic-v4](https://gym.openai.com/envs/TimePilotDeterministic-v4)|Box(210, 160, 3)|Discrete(10)|(-inf, inf)|100000|100|None|
| [TimePilotNoFrameskip-v0](https://gym.openai.com/envs/TimePilotNoFrameskip-v0)|Box(210, 160, 3)|Discrete(10)|(-inf, inf)|400000|100|None|
| [TimePilotNoFrameskip-v4](https://gym.openai.com/envs/TimePilotNoFrameskip-v4)|Box(210, 160, 3)|Discrete(10)|(-inf, inf)|400000|100|None|
| [UpNDown-v0](https://gym.openai.com/envs/UpNDown-v0)|Box(210, 160, 3)|Discrete(6)|(-inf, inf)|10000|100|None|
| [UpNDown-v4](https://gym.openai.com/envs/UpNDown-v4)|Box(210, 160, 3)|Discrete(6)|(-inf, inf)|100000|100|None|
| [UpNDownDeterministic-v0](https://gym.openai.com/envs/UpNDownDeterministic-v0)|Box(210, 160, 3)|Discrete(6)|(-inf, inf)|100000|100|None|
| [UpNDownDeterministic-v4](https://gym.openai.com/envs/UpNDownDeterministic-v4)|Box(210, 160, 3)|Discrete(6)|(-inf, inf)|100000|100|None|
| [UpNDownNoFrameskip-v0](https://gym.openai.com/envs/UpNDownNoFrameskip-v0)|Box(210, 160, 3)|Discrete(6)|(-inf, inf)|400000|100|None|
| [UpNDownNoFrameskip-v4](https://gym.openai.com/envs/UpNDownNoFrameskip-v4)|Box(210, 160, 3)|Discrete(6)|(-inf, inf)|400000|100|None|
| [Venture-v0](https://gym.openai.com/envs/Venture-v0)|Box(210, 160, 3)|Discrete(18)|(-inf, inf)|10000|100|None|
| [Venture-v4](https://gym.openai.com/envs/Venture-v4)|Box(210, 160, 3)|Discrete(18)|(-inf, inf)|100000|100|None|
| [VentureDeterministic-v0](https://gym.openai.com/envs/VentureDeterministic-v0)|Box(210, 160, 3)|Discrete(18)|(-inf, inf)|100000|100|None|
| [VentureDeterministic-v4](https://gym.openai.com/envs/VentureDeterministic-v4)|Box(210, 160, 3)|Discrete(18)|(-inf, inf)|100000|100|None|
| [VentureNoFrameskip-v0](https://gym.openai.com/envs/VentureNoFrameskip-v0)|Box(210, 160, 3)|Discrete(18)|(-inf, inf)|400000|100|None|
| [VentureNoFrameskip-v4](https://gym.openai.com/envs/VentureNoFrameskip-v4)|Box(210, 160, 3)|Discrete(18)|(-inf, inf)|400000|100|None|
| [YarsRevenge-v0](https://gym.openai.com/envs/YarsRevenge-v0)|Box(210, 160, 3)|Discrete(18)|(-inf, inf)|10000|100|None|
| [YarsRevenge-v4](https://gym.openai.com/envs/YarsRevenge-v4)|Box(210, 160, 3)|Discrete(18)|(-inf, inf)|100000|100|None|
| [YarsRevengeDeterministic-v0](https://gym.openai.com/envs/YarsRevengeDeterministic-v0)|Box(210, 160, 3)|Discrete(18)|(-inf, inf)|100000|100|None|
| [YarsRevengeDeterministic-v4](https://gym.openai.com/envs/YarsRevengeDeterministic-v4)|Box(210, 160, 3)|Discrete(18)|(-inf, inf)|100000|100|None|
| [YarsRevengeNoFrameskip-v0](https://gym.openai.com/envs/YarsRevengeNoFrameskip-v0)|Box(210, 160, 3)|Discrete(18)|(-inf, inf)|400000|100|None|
| [YarsRevengeNoFrameskip-v4](https://gym.openai.com/envs/YarsRevengeNoFrameskip-v4)|Box(210, 160, 3)|Discrete(18)|(-inf, inf)|400000|100|None|
| [Zaxxon-v0](https://gym.openai.com/envs/Zaxxon-v0)|Box(210, 160, 3)|Discrete(18)|(-inf, inf)|10000|100|None|
| [Zaxxon-v4](https://gym.openai.com/envs/Zaxxon-v4)|Box(210, 160, 3)|Discrete(18)|(-inf, inf)|100000|100|None|
| [ZaxxonDeterministic-v0](https://gym.openai.com/envs/ZaxxonDeterministic-v0)|Box(210, 160, 3)|Discrete(18)|(-inf, inf)|100000|100|None|
| [ZaxxonDeterministic-v4](https://gym.openai.com/envs/ZaxxonDeterministic-v4)|Box(210, 160, 3)|Discrete(18)|(-inf, inf)|100000|100|None|
| [ZaxxonNoFrameskip-v0](https://gym.openai.com/envs/ZaxxonNoFrameskip-v0)|Box(210, 160, 3)|Discrete(18)|(-inf, inf)|400000|100|None|
| [ZaxxonNoFrameskip-v4](https://gym.openai.com/envs/ZaxxonNoFrameskip-v4)|Box(210, 160, 3)|Discrete(18)|(-inf, inf)|400000|100|None|
| [JourneyEscape-v0](https://gym.openai.com/envs/JourneyEscape-v0)|Box(230, 160, 3)|Discrete(16)|(-inf, inf)|10000|100|None|
| [JourneyEscape-v4](https://gym.openai.com/envs/JourneyEscape-v4)|Box(230, 160, 3)|Discrete(16)|(-inf, inf)|100000|100|None|
| [JourneyEscapeDeterministic-v0](https://gym.openai.com/envs/JourneyEscapeDeterministic-v0)|Box(230, 160, 3)|Discrete(16)|(-inf, inf)|100000|100|None|
| [JourneyEscapeDeterministic-v4](https://gym.openai.com/envs/JourneyEscapeDeterministic-v4)|Box(230, 160, 3)|Discrete(16)|(-inf, inf)|100000|100|None|
| [JourneyEscapeNoFrameskip-v0](https://gym.openai.com/envs/JourneyEscapeNoFrameskip-v0)|Box(230, 160, 3)|Discrete(16)|(-inf, inf)|400000|100|None|
| [JourneyEscapeNoFrameskip-v4](https://gym.openai.com/envs/JourneyEscapeNoFrameskip-v4)|Box(230, 160, 3)|Discrete(16)|(-inf, inf)|400000|100|None|
| [Adventure-v0](https://gym.openai.com/envs/Adventure-v0)|Box(250, 160, 3)|Discrete(18)|(-inf, inf)|10000|100|None|
| [Adventure-v4](https://gym.openai.com/envs/Adventure-v4)|Box(250, 160, 3)|Discrete(18)|(-inf, inf)|100000|100|None|
| [AdventureDeterministic-v0](https://gym.openai.com/envs/AdventureDeterministic-v0)|Box(250, 160, 3)|Discrete(18)|(-inf, inf)|100000|100|None|
| [AdventureDeterministic-v4](https://gym.openai.com/envs/AdventureDeterministic-v4)|Box(250, 160, 3)|Discrete(18)|(-inf, inf)|100000|100|None|
| [AdventureNoFrameskip-v0](https://gym.openai.com/envs/AdventureNoFrameskip-v0)|Box(250, 160, 3)|Discrete(18)|(-inf, inf)|400000|100|None|
| [AdventureNoFrameskip-v4](https://gym.openai.com/envs/AdventureNoFrameskip-v4)|Box(250, 160, 3)|Discrete(18)|(-inf, inf)|400000|100|None|
| [AirRaid-v0](https://gym.openai.com/envs/AirRaid-v0)|Box(250, 160, 3)|Discrete(6)|(-inf, inf)|10000|100|None|
| [AirRaid-v4](https://gym.openai.com/envs/AirRaid-v4)|Box(250, 160, 3)|Discrete(6)|(-inf, inf)|100000|100|None|
| [AirRaidDeterministic-v0](https://gym.openai.com/envs/AirRaidDeterministic-v0)|Box(250, 160, 3)|Discrete(6)|(-inf, inf)|100000|100|None|
| [AirRaidDeterministic-v4](https://gym.openai.com/envs/AirRaidDeterministic-v4)|Box(250, 160, 3)|Discrete(6)|(-inf, inf)|100000|100|None|
| [AirRaidNoFrameskip-v0](https://gym.openai.com/envs/AirRaidNoFrameskip-v0)|Box(250, 160, 3)|Discrete(6)|(-inf, inf)|400000|100|None|
| [AirRaidNoFrameskip-v4](https://gym.openai.com/envs/AirRaidNoFrameskip-v4)|Box(250, 160, 3)|Discrete(6)|(-inf, inf)|400000|100|None|
| [Amidar-v0](https://gym.openai.com/envs/Amidar-v0)|Box(250, 160, 3)|Discrete(10)|(-inf, inf)|10000|100|None|
| [Amidar-v4](https://gym.openai.com/envs/Amidar-v4)|Box(250, 160, 3)|Discrete(10)|(-inf, inf)|100000|100|None|
| [AmidarDeterministic-v0](https://gym.openai.com/envs/AmidarDeterministic-v0)|Box(250, 160, 3)|Discrete(10)|(-inf, inf)|100000|100|None|
| [AmidarDeterministic-v4](https://gym.openai.com/envs/AmidarDeterministic-v4)|Box(250, 160, 3)|Discrete(10)|(-inf, inf)|100000|100|None|
| [AmidarNoFrameskip-v0](https://gym.openai.com/envs/AmidarNoFrameskip-v0)|Box(250, 160, 3)|Discrete(10)|(-inf, inf)|400000|100|None|
| [AmidarNoFrameskip-v4](https://gym.openai.com/envs/AmidarNoFrameskip-v4)|Box(250, 160, 3)|Discrete(10)|(-inf, inf)|400000|100|None|
| [Assault-v0](https://gym.openai.com/envs/Assault-v0)|Box(250, 160, 3)|Discrete(7)|(-inf, inf)|10000|100|None|
| [Assault-v4](https://gym.openai.com/envs/Assault-v4)|Box(250, 160, 3)|Discrete(7)|(-inf, inf)|100000|100|None|
| [AssaultDeterministic-v0](https://gym.openai.com/envs/AssaultDeterministic-v0)|Box(250, 160, 3)|Discrete(7)|(-inf, inf)|100000|100|None|
| [AssaultDeterministic-v4](https://gym.openai.com/envs/AssaultDeterministic-v4)|Box(250, 160, 3)|Discrete(7)|(-inf, inf)|100000|100|None|
| [AssaultNoFrameskip-v0](https://gym.openai.com/envs/AssaultNoFrameskip-v0)|Box(250, 160, 3)|Discrete(7)|(-inf, inf)|400000|100|None|
| [AssaultNoFrameskip-v4](https://gym.openai.com/envs/AssaultNoFrameskip-v4)|Box(250, 160, 3)|Discrete(7)|(-inf, inf)|400000|100|None|
| [BankHeist-v0](https://gym.openai.com/envs/BankHeist-v0)|Box(250, 160, 3)|Discrete(18)|(-inf, inf)|10000|100|None|
| [BankHeist-v4](https://gym.openai.com/envs/BankHeist-v4)|Box(250, 160, 3)|Discrete(18)|(-inf, inf)|100000|100|None|
| [BankHeistDeterministic-v0](https://gym.openai.com/envs/BankHeistDeterministic-v0)|Box(250, 160, 3)|Discrete(18)|(-inf, inf)|100000|100|None|
| [BankHeistDeterministic-v4](https://gym.openai.com/envs/BankHeistDeterministic-v4)|Box(250, 160, 3)|Discrete(18)|(-inf, inf)|100000|100|None|
| [BankHeistNoFrameskip-v0](https://gym.openai.com/envs/BankHeistNoFrameskip-v0)|Box(250, 160, 3)|Discrete(18)|(-inf, inf)|400000|100|None|
| [BankHeistNoFrameskip-v4](https://gym.openai.com/envs/BankHeistNoFrameskip-v4)|Box(250, 160, 3)|Discrete(18)|(-inf, inf)|400000|100|None|
| [Carnival-v0](https://gym.openai.com/envs/Carnival-v0)|Box(250, 160, 3)|Discrete(6)|(-inf, inf)|10000|100|None|
| [Carnival-v4](https://gym.openai.com/envs/Carnival-v4)|Box(250, 160, 3)|Discrete(6)|(-inf, inf)|100000|100|None|
| [CarnivalDeterministic-v0](https://gym.openai.com/envs/CarnivalDeterministic-v0)|Box(250, 160, 3)|Discrete(6)|(-inf, inf)|100000|100|None|
| [CarnivalDeterministic-v4](https://gym.openai.com/envs/CarnivalDeterministic-v4)|Box(250, 160, 3)|Discrete(6)|(-inf, inf)|100000|100|None|
| [CarnivalNoFrameskip-v0](https://gym.openai.com/envs/CarnivalNoFrameskip-v0)|Box(250, 160, 3)|Discrete(6)|(-inf, inf)|400000|100|None|
| [CarnivalNoFrameskip-v4](https://gym.openai.com/envs/CarnivalNoFrameskip-v4)|Box(250, 160, 3)|Discrete(6)|(-inf, inf)|400000|100|None|
| [Centipede-v0](https://gym.openai.com/envs/Centipede-v0)|Box(250, 160, 3)|Discrete(18)|(-inf, inf)|10000|100|None|
| [Centipede-v4](https://gym.openai.com/envs/Centipede-v4)|Box(250, 160, 3)|Discrete(18)|(-inf, inf)|100000|100|None|
| [CentipedeDeterministic-v0](https://gym.openai.com/envs/CentipedeDeterministic-v0)|Box(250, 160, 3)|Discrete(18)|(-inf, inf)|100000|100|None|
| [CentipedeDeterministic-v4](https://gym.openai.com/envs/CentipedeDeterministic-v4)|Box(250, 160, 3)|Discrete(18)|(-inf, inf)|100000|100|None|
| [CentipedeNoFrameskip-v0](https://gym.openai.com/envs/CentipedeNoFrameskip-v0)|Box(250, 160, 3)|Discrete(18)|(-inf, inf)|400000|100|None|
| [CentipedeNoFrameskip-v4](https://gym.openai.com/envs/CentipedeNoFrameskip-v4)|Box(250, 160, 3)|Discrete(18)|(-inf, inf)|400000|100|None|
| [DoubleDunk-v0](https://gym.openai.com/envs/DoubleDunk-v0)|Box(250, 160, 3)|Discrete(18)|(-inf, inf)|10000|100|None|
| [DoubleDunk-v4](https://gym.openai.com/envs/DoubleDunk-v4)|Box(250, 160, 3)|Discrete(18)|(-inf, inf)|100000|100|None|
| [DoubleDunkDeterministic-v0](https://gym.openai.com/envs/DoubleDunkDeterministic-v0)|Box(250, 160, 3)|Discrete(18)|(-inf, inf)|100000|100|None|
| [DoubleDunkDeterministic-v4](https://gym.openai.com/envs/DoubleDunkDeterministic-v4)|Box(250, 160, 3)|Discrete(18)|(-inf, inf)|100000|100|None|
| [DoubleDunkNoFrameskip-v0](https://gym.openai.com/envs/DoubleDunkNoFrameskip-v0)|Box(250, 160, 3)|Discrete(18)|(-inf, inf)|400000|100|None|
| [DoubleDunkNoFrameskip-v4](https://gym.openai.com/envs/DoubleDunkNoFrameskip-v4)|Box(250, 160, 3)|Discrete(18)|(-inf, inf)|400000|100|None|
| [Gopher-v0](https://gym.openai.com/envs/Gopher-v0)|Box(250, 160, 3)|Discrete(8)|(-inf, inf)|10000|100|None|
| [Gopher-v4](https://gym.openai.com/envs/Gopher-v4)|Box(250, 160, 3)|Discrete(8)|(-inf, inf)|100000|100|None|
| [GopherDeterministic-v0](https://gym.openai.com/envs/GopherDeterministic-v0)|Box(250, 160, 3)|Discrete(8)|(-inf, inf)|100000|100|None|
| [GopherDeterministic-v4](https://gym.openai.com/envs/GopherDeterministic-v4)|Box(250, 160, 3)|Discrete(8)|(-inf, inf)|100000|100|None|
| [GopherNoFrameskip-v0](https://gym.openai.com/envs/GopherNoFrameskip-v0)|Box(250, 160, 3)|Discrete(8)|(-inf, inf)|400000|100|None|
| [GopherNoFrameskip-v4](https://gym.openai.com/envs/GopherNoFrameskip-v4)|Box(250, 160, 3)|Discrete(8)|(-inf, inf)|400000|100|None|
| [Pooyan-v0](https://gym.openai.com/envs/Pooyan-v0)|Box(250, 160, 3)|Discrete(6)|(-inf, inf)|10000|100|None|
| [Pooyan-v4](https://gym.openai.com/envs/Pooyan-v4)|Box(250, 160, 3)|Discrete(6)|(-inf, inf)|100000|100|None|
| [PooyanDeterministic-v0](https://gym.openai.com/envs/PooyanDeterministic-v0)|Box(250, 160, 3)|Discrete(6)|(-inf, inf)|100000|100|None|
| [PooyanDeterministic-v4](https://gym.openai.com/envs/PooyanDeterministic-v4)|Box(250, 160, 3)|Discrete(6)|(-inf, inf)|100000|100|None|
| [PooyanNoFrameskip-v0](https://gym.openai.com/envs/PooyanNoFrameskip-v0)|Box(250, 160, 3)|Discrete(6)|(-inf, inf)|400000|100|None|
| [PooyanNoFrameskip-v4](https://gym.openai.com/envs/PooyanNoFrameskip-v4)|Box(250, 160, 3)|Discrete(6)|(-inf, inf)|400000|100|None|
| [Skiing-v0](https://gym.openai.com/envs/Skiing-v0)|Box(250, 160, 3)|Discrete(3)|(-inf, inf)|10000|100|None|
| [Skiing-v4](https://gym.openai.com/envs/Skiing-v4)|Box(250, 160, 3)|Discrete(3)|(-inf, inf)|100000|100|None|
| [SkiingDeterministic-v0](https://gym.openai.com/envs/SkiingDeterministic-v0)|Box(250, 160, 3)|Discrete(3)|(-inf, inf)|100000|100|None|
| [SkiingDeterministic-v4](https://gym.openai.com/envs/SkiingDeterministic-v4)|Box(250, 160, 3)|Discrete(3)|(-inf, inf)|100000|100|None|
| [SkiingNoFrameskip-v0](https://gym.openai.com/envs/SkiingNoFrameskip-v0)|Box(250, 160, 3)|Discrete(3)|(-inf, inf)|400000|100|None|
| [SkiingNoFrameskip-v4](https://gym.openai.com/envs/SkiingNoFrameskip-v4)|Box(250, 160, 3)|Discrete(3)|(-inf, inf)|400000|100|None|
| [Tennis-v0](https://gym.openai.com/envs/Tennis-v0)|Box(250, 160, 3)|Discrete(18)|(-inf, inf)|10000|100|None|
| [Tennis-v4](https://gym.openai.com/envs/Tennis-v4)|Box(250, 160, 3)|Discrete(18)|(-inf, inf)|100000|100|None|
| [TennisDeterministic-v0](https://gym.openai.com/envs/TennisDeterministic-v0)|Box(250, 160, 3)|Discrete(18)|(-inf, inf)|100000|100|None|
| [TennisDeterministic-v4](https://gym.openai.com/envs/TennisDeterministic-v4)|Box(250, 160, 3)|Discrete(18)|(-inf, inf)|100000|100|None|
| [TennisNoFrameskip-v0](https://gym.openai.com/envs/TennisNoFrameskip-v0)|Box(250, 160, 3)|Discrete(18)|(-inf, inf)|400000|100|None|
| [TennisNoFrameskip-v4](https://gym.openai.com/envs/TennisNoFrameskip-v4)|Box(250, 160, 3)|Discrete(18)|(-inf, inf)|400000|100|None|
| [Tutankham-v0](https://gym.openai.com/envs/Tutankham-v0)|Box(250, 160, 3)|Discrete(8)|(-inf, inf)|10000|100|None|
| [Tutankham-v4](https://gym.openai.com/envs/Tutankham-v4)|Box(250, 160, 3)|Discrete(8)|(-inf, inf)|100000|100|None|
| [TutankhamDeterministic-v0](https://gym.openai.com/envs/TutankhamDeterministic-v0)|Box(250, 160, 3)|Discrete(8)|(-inf, inf)|100000|100|None|
| [TutankhamDeterministic-v4](https://gym.openai.com/envs/TutankhamDeterministic-v4)|Box(250, 160, 3)|Discrete(8)|(-inf, inf)|100000|100|None|
| [TutankhamNoFrameskip-v0](https://gym.openai.com/envs/TutankhamNoFrameskip-v0)|Box(250, 160, 3)|Discrete(8)|(-inf, inf)|400000|100|None|
| [TutankhamNoFrameskip-v4](https://gym.openai.com/envs/TutankhamNoFrameskip-v4)|Box(250, 160, 3)|Discrete(8)|(-inf, inf)|400000|100|None|
| [VideoPinball-v0](https://gym.openai.com/envs/VideoPinball-v0)|Box(250, 160, 3)|Discrete(9)|(-inf, inf)|10000|100|None|
| [VideoPinball-v4](https://gym.openai.com/envs/VideoPinball-v4)|Box(250, 160, 3)|Discrete(9)|(-inf, inf)|100000|100|None|
| [VideoPinballDeterministic-v0](https://gym.openai.com/envs/VideoPinballDeterministic-v0)|Box(250, 160, 3)|Discrete(9)|(-inf, inf)|100000|100|None|
| [VideoPinballDeterministic-v4](https://gym.openai.com/envs/VideoPinballDeterministic-v4)|Box(250, 160, 3)|Discrete(9)|(-inf, inf)|100000|100|None|
| [VideoPinballNoFrameskip-v0](https://gym.openai.com/envs/VideoPinballNoFrameskip-v0)|Box(250, 160, 3)|Discrete(9)|(-inf, inf)|400000|100|None|
| [VideoPinballNoFrameskip-v4](https://gym.openai.com/envs/VideoPinballNoFrameskip-v4)|Box(250, 160, 3)|Discrete(9)|(-inf, inf)|400000|100|None|
| [WizardOfWor-v0](https://gym.openai.com/envs/WizardOfWor-v0)|Box(250, 160, 3)|Discrete(10)|(-inf, inf)|10000|100|None|
| [WizardOfWor-v4](https://gym.openai.com/envs/WizardOfWor-v4)|Box(250, 160, 3)|Discrete(10)|(-inf, inf)|100000|100|None|
| [WizardOfWorDeterministic-v0](https://gym.openai.com/envs/WizardOfWorDeterministic-v0)|Box(250, 160, 3)|Discrete(10)|(-inf, inf)|100000|100|None|
| [WizardOfWorDeterministic-v4](https://gym.openai.com/envs/WizardOfWorDeterministic-v4)|Box(250, 160, 3)|Discrete(10)|(-inf, inf)|100000|100|None|
| [WizardOfWorNoFrameskip-v0](https://gym.openai.com/envs/WizardOfWorNoFrameskip-v0)|Box(250, 160, 3)|Discrete(10)|(-inf, inf)|400000|100|None|
| [WizardOfWorNoFrameskip-v4](https://gym.openai.com/envs/WizardOfWorNoFrameskip-v4)|Box(250, 160, 3)|Discrete(10)|(-inf, inf)|400000|100|None|
| [Roulette-v0](https://gym.openai.com/envs/Roulette-v0)|Discrete(1)|Discrete(38)|(-inf, inf)|100|100|None|
| [Reverse-v0](https://gym.openai.com/envs/Reverse-v0)|Discrete(3)|Tuple(Discrete(2), Discrete(2), Discrete(2))|(-inf, inf)|200|100|25.0|
| [ReversedAddition-v0](https://gym.openai.com/envs/ReversedAddition-v0)|Discrete(4)|Tuple(Discrete(4), Discrete(2), Discrete(3))|(-inf, inf)|200|100|25.0|
| [ReversedAddition3-v0](https://gym.openai.com/envs/ReversedAddition3-v0)|Discrete(4)|Tuple(Discrete(4), Discrete(2), Discrete(3))|(-inf, inf)|200|100|25.0|
| [GuessingGame-v0](https://gym.openai.com/envs/GuessingGame-v0)|Discrete(4)|Box(1,)|(-inf, inf)|200|100|None|
| [HotterColder-v0](https://gym.openai.com/envs/HotterColder-v0)|Discrete(4)|Box(1,)|(-inf, inf)|200|100|None|
| [NChain-v0](https://gym.openai.com/envs/NChain-v0)|Discrete(5)|Discrete(2)|(-inf, inf)|1000|100|None|
| [Copy-v0](https://gym.openai.com/envs/Copy-v0)|Discrete(6)|Tuple(Discrete(2), Discrete(2), Discrete(5))|(-inf, inf)|200|100|25.0|
| [RepeatCopy-v0](https://gym.openai.com/envs/RepeatCopy-v0)|Discrete(6)|Tuple(Discrete(2), Discrete(2), Discrete(5))|(-inf, inf)|200|100|75.0|
| [DuplicatedInput-v0](https://gym.openai.com/envs/DuplicatedInput-v0)|Discrete(6)|Tuple(Discrete(2), Discrete(2), Discrete(5))|(-inf, inf)|200|100|9.0|
| [FrozenLake-v0](https://gym.openai.com/envs/FrozenLake-v0)|Discrete(16)|Discrete(4)|(0, 1)|100|100|0.78|
| [CliffWalking-v0](https://gym.openai.com/envs/CliffWalking-v0)|Discrete(48)|Discrete(4)|(-inf, inf)|None|100|None|
| [FrozenLake8x8-v0](https://gym.openai.com/envs/FrozenLake8x8-v0)|Discrete(64)|Discrete(4)|(0, 1)|200|100|0.99|
| [Taxi-v2](https://gym.openai.com/envs/Taxi-v2)|Discrete(500)|Discrete(6)|(-inf, inf)|200|100|8|
| [KellyCoinflipGeneralized-v0](https://gym.openai.com/envs/KellyCoinflipGeneralized-v0)|Tuple(Box(1,), Discrete(283), Discrete(283), Discrete(283), Box(1,))|Discrete(28800)|(0, 288.0)|None|100|None|
| [KellyCoinflip-v0](https://gym.openai.com/envs/KellyCoinflip-v0)|Tuple(Box(1,), Discrete(301))|Discrete(25000)|(0, 250.0)|None|100|246.61|
| [Blackjack-v0](https://gym.openai.com/envs/Blackjack-v0)|Tuple(Discrete(32), Discrete(11), Discrete(2))|Discrete(2)|(-inf, inf)|None|100|None|
