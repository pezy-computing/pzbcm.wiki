# pzbcm_delay

https://github.com/pezy-computing/pzbcm/tree/master/pzbcm_delay

## Overview

This module delays the input data.

## Parameters

| name          | type/width | default value    |
|:--------------|:-----------|:-----------------|
| DELAY         | int        | 1                |
| WIDTH         | int        | 1                |
| TYPE          | type       | logic[WIDTH-1:0] |
| INITIAL_VALUE | TYPE       | TYPE'(0)         |

* DELAY
    * Specify how many clock cycles the input data is delayed.
* WIDTH/TYPE
    * Width/Type of the input/output data
* INITIAL_VALUE
    * Initial value of the output data

## IO ports

| name    | direction | type/width | note                     |
|:--------|:----------|:-----------|:-------------------------|
| i_clk   | input     | 1          | clock                    |
| i_rst_n | input     | 1          | reset (async/low active) |
| i_d     | input     | TYPE       | input data               |
| o_d     | output    | TYPE       | delayed output data      |