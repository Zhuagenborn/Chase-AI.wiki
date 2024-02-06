The game configuration is in the `src/config.json` file. There are some important options.

- The probability (density) of different terrains.

  ```json
  "terrainProb": {
      "wall": 0.25,
      "bush": 0.2
  },
  ```

- The move cost of different terrains.

  ```json
  "moveCost": {
      "grass": 1,
      "bush": 10
  },
  ```

- The strategy weight for different roles.

  ```json
  "strategyWeights": {
      "agent": {
          "random": 1
      },

      "enemy": {
          "random": 0.2,
          "moveClose": 0.3,
          "aStar": 1
      }
  }
  ```