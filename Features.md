# Explanation
Trashlib adds some custom [generated feature](https://minecraft.wiki/w/Feature) types. They are listed here, with examples.

# Features & Examples
## Crystal Spike
Generates a large crystal that protrudes outwards in two opposing directions.
Uses `SimpleBlockFeatureConfig` for configuration.

```json
{
  "type": "trashlib:crystal_spike",
  "config": {
    "to_place": {
      "type": "simple_state_provider",
      "state": {
        "Name": "netheragain:prismite_block"
      }
    }
  }
}
```
![image](https://github.com/user-attachments/assets/a040c3a4-b884-46a0-90a6-d51d6193e259)
