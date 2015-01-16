## An Aspect-Oriented Language Parser

### Overview

The parser is implemented in C++ using bison and flex. The parser is plugged into node.js for testing. The output format is JSON. The output JSON represents a tree of features.

### Operation

The spec file is parsed and checked against the grammar. Syntax errors are reported including line number and column.

### Usage of test package

```
$ ./asp.sh <file>
```
file is the spec file.

```
$ tar zxf asp.v1.tgz 
$ ./asp.sh bicycle.spec
{ front_set: 
[ { handle_bar: 'Handle Bar' }, 
{ handle_grip: 'Handle Grip' }, 
{ fork: 'Fork' } ], 
cmt: 'Front Set' } 
{ gears_set: [], cmt: 'Gear Set' } 
{ brakes_set: [ { front_brakes: 'Front Brakes' } ], 
cmt: 'Break Set' } 
{ frame: 
[ { top_tube: 'Top Tube' }, 
{ down_tube: 'Down Tube' }, 
{ seat_tube: 'Seat Tube' }, 
{ seat_stay: 'Seat Stay' } ], 
cmt: 'Frame' } 
{ saddle_set: [ { saddle: 'Saddle' } ], cmt: 'Saddle Set' } 
{ wheels_set: [ { tire: 'Tire' }, { spokes: 'Spokes' }, { rim: 'Rim' } ], 
cmt: 'Wheel Set' } 
{ chain_set: [ { chain: 'Chain' } ], cmt: 'Chain Set' } 
{ pedal_set: [ { pedal: 'Pedal' }, { pedal: 'Pedal' }, { crank: 'Crank' } ], 
cmt: 'Pedal Set' } 
{ bicycle: [], cmt: 'Bicycle' } 
{ hub_bicycle: [ { hub_gears: 'Hub Gears' } ], 
cmt: 'Hub Bicycle' } 
{ mirror_bicycle: [ { mirror: 'Mirror' } ], 
cmt: 'Mirror Bicycle' } 
{ one_bicycle: 
[ { handle_bar: 'Handle Bar' }, 
{ handle_grip: 'Handle Grip' }, 
{ fork: 'Fork' }, 
{ hub_gears: 'Hub Gears' }, 
{ front_brakes: 'Front Brakes' }, 
{ rear_brakes: 'Rear Breaks' }, 
{ top_tube: 'Top Tube' }, 
{ down_tube: 'Down Tube' }, 
{ seat_tube: 'Seat Tube' }, 
{ seat_stay: 'Seat Stay' }, 
{ chain_stay: 'Chain Stay' }, 
{ saddle: 'Saddle' }, 
{ tire: 'Tire' }, 
{ spokes: 'Spokes' }, 
{ rim: 'Rim' }, 
{ hub: 'Hub' }, 
{ chain: 'Chain' }, 
{ chain_rings: 'Chain Rings' }, 
{ pedal: 'Pedal' } ], 
cmt: 'once bicycle' } 
```


