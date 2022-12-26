# pzbcm_synchronizer

https://github.com/pezy-computing/pzbcm/tree/master/pzbcm_synchronizer

## Overview

This module implements CDC synchronizer module using multiple FF scheme.

## Parameters

| name          | type/width | default value                      |
|:--------------|:-----------|:-----------------------------------|
| WIDTH         | int        | 1                                  |
| STAGES        | int        | `PZBCM_SYNCHRONIZER_DEFAULT_STAGES |
| INITIAL_VALUE | WIDTH      | all bits 0                         |

## IO ports

| name    | direction | type/width | note                                        |
|:--------|:----------|:-----------|:--------------------------------------------|
| i_clk   | input     | 1          | desitination side clock                     |
| i_rst_n | input     | 1          | desitination  side reset (async/low active) |
| i_d     | input     | WIDTH      | input data                                  |
| o_d     | output    | WIDTH      | output data                                 |

## Custom implementation

ASIC vendor may request you to use a special implementation for your CDC logic, for example using a multi-bit FF cell. This module supports such request. This section dsecribes how to do that.

You need to create a include file named `pzbcm_synchronizer_custom_implementation.svh`.
This file contatins your CDC logic. An exmaple is like below.

```systemverilog
if (WIDTH == 2) : g_sync_2
  mbff_2 u_sync (
    .i_clk    (i_clk    ),
    .i_rst_n  (i_rst_n  ),
    .i_d0     (i_d[i]   ),
    .i_d1     (d[0]     ),
    .o_d0     (d[0]     ),
    .o_d1     (d[1]     )
  );
end
```

Location of this include file should be where can be tranced from the location of PZBCM.
For exmaple, you put PZBCM to /path/to/pzbcm/pzbcm then allowed locations are:

* `/`
* `/path`
* `/path/to`
* `/path/to/pzbcm`