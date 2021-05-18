| Binary | Decimal | Action   | Path                                     | Value    | json                                                            |
|--------|---------|----------|------------------------------------------|----------|-----------------------------------------------------------------|
| 0001   | 1       | +1       | steering.autopilot.actions.adjustHeading | 1        | {"path":"steering.autopilot.actions.adjustHeading","value":1}   |
| 0010   | 2       | +10      | steering.autopilot.actions.adjustHeading | 10       | {"path":"steering.autopilot.actions.adjustHeading","value":10}  |
| 0011   | 3       | Tack SB  | steering.autopilot.actions.tack          | starbord | {"path":"steering.autopilot.actions.tack","value":"starboard"}  |
| 0100   | 4       | -1       | steering.autopilot.actions.adjustHeading | -1       | {"path":"steering.autopilot.actions.adjustHeading","value":-1}  |
| 0101   | 5       | Auto     | vessels.self.steering.autopilot.state    | auto     | {"path":"steering.autopilot.state","value":"auto"}              |
| 0110   | 6       | Wind     | vessels.self.steering.autopilot.state    | wind     | {"path":"steering.autopilot.state","value":"wind"}              |
| 1000   | 8       | -10      | steering.autopilot.actions.adjustHeading | -10      | {"path":"steering.autopilot.actions.adjustHeading","value":-10} |
| 1001   | 9       | Stby     | vessels.self.steering.autopilot.state    | standby  | {"path":"steering.autopilot.state","value":"standby"}           |
| 1010   | 10      | Route    | vessels.self.steering.autopilot.state    | route    | {"path":"steering.autopilot.state","value":"route"}             |
| 1100   | 12      | Tack PS  | steering.autopilot.actions.tack          | port     | {"path":"steering.autopilot.actions.tack","value":"port"}       |
| 1110   | 14      | Key lock | -                                        | -        | -                                                               |