# Builtins

Builtins are internal methods exposed to the Lua Addons. 


## List


## Reference


### get_metric

```lua
get_metric(<str:metric_name>) -> <?:?> 
```

get_metric will retrieve an internal metric from the game client, type and value is variable based on the metric name passed in.

| Metric                       | Type    | Default | Notes |
| ---------------------------- | ------- | ------- | ----- |
| weapon::recharge             | float   | 0.0     | Returns the current recharge percent of the players equipped equipment, from 0.0 being just used, to 1.0 is ready to use. |
| weapon::durability           | float   | 0.0     | Returns the durability of the players equipped item in the range 0.0 (broken) to 1.0 (fully repaired). |
| weapon::ammo_count_uses      | int     | -1      | Gets the ammo count of the current equipped item, as uses. |
| weapon::ammo_count_absolute  | int     | -1      | Gets the ammo count of the current equipped item. |