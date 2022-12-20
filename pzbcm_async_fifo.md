# pzbcm_async_fifo

## Overview

This implements a dual clock asynchronous FIFO.

## Parameters

### WIDTH

Width of input/output data.

### TYPE

Type of input/output data. `logic[WIDTH-1:0]` is its default.

### STAGES

This is specify how many FFs used for CDC.

### DEPTH

This is specify how many entries in the FIFO. Its default value is calcurated by the [calc_default_depth](https://github.com/pezy-computing/pzbcm/blob/4148cead1e88bc9e1fa843d7697601c3f11d0b43/pzbcm_async_fifo/pzbcm_async_fifo_pkg.sv#L7) function.

### THRESHOLD

This is specify the threshold value for the almost full status.

### USE_OUT_DATA_RESET

If this is set to 1 the output FF will be reset when the reset signal is asserted.

### INITIAL_OUT_DATA

This is to specify the reset value of the output FF.

