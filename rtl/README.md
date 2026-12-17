# Synchronous FIFO in Verilog

`sync_fifo` buffers words between a producer and a consumer that share one clock. Each accepted write adds a word to the queue. Each accepted read returns the oldest word. The default configuration holds eight 32-bit words (32 bytes total).

## Parameters

| Parameter | Default | Meaning |
|---|---:|---|
| `fifo_depth` | 8 | Number of words. Use a power of two of at least 2 because the address bits wrap at a power-of-two boundary. |
| `data_width` | 32 | Bits per word. Use a positive integer. |

## Ports

| Signal | Direction | Function |
|---|---|---|
| `clk` | Input | Rising edge triggers reads, writes, and reset. |
| `rst_n` | Input | Synchronous active-low reset. A rising edge with this input low clears both pointers and the output register, regardless of chip select. |
| `cs` | Input | Set high to enable transfers. |
| `data_in` | Input | Word sampled on an accepted write, `data_width` bits wide. |
| `write_en` | Input | Requests one write. |
| `read_en` | Input | Requests one read. |
| `data_out` | Output | Registered word, updated on an accepted read. Holds the last value between reads and clears on reset. |
| `empty` | Output | High when the FIFO contains zero queued words. |
| `full` | Output | High when all storage locations contain queued words. |

## How the pointers work

The memory array stores one word per location. The write pointer selects the next free location, and the read pointer selects the oldest queued word. Each pointer advances only when its respective transfer succeeds.

With a depth of 8, each pointer is four bits wide. Its lower three bits select locations 0 through 7. Its upper bit toggles each time the pointer wraps. This extra bit distinguishes two cases where both pointers select the same location:

| Read pointer | Write pointer | Interpretation |
|---|---|---|
| `0000` | `0000` | All bits match. The FIFO is empty after reset. |
| `0000` | `1000` | After eight writes without a read, both point to location 0, but the wrap bits differ. The FIFO is full. |

Reset logically discards queued data by resetting the pointers. The storage array itself retains its contents, and the empty flag blocks reads until a new word is written.

## Read and write timing

With `rst_n = 1` and `cs = 1`, a rising edge accepts a write when `write_en && !full` and a read when `read_en && !empty`. Both checks use the flags from **before the edge**. If both enables are high, the result depends on the starting state.

| State before the edge | Accepted transfer | Effect |
|---|---|---|
| Empty | Write only | Stores the incoming word. It can be read on a later edge. |
| Partially filled | Read and write | Returns the oldest word and adds the incoming word. Occupancy stays the same. |
| Full | Read only | Returns the oldest word and frees one location. A write can succeed on the next edge. |

## Example clock sequence

Each row shows the expected state just after a rising edge. Chip select is high throughout, and reset is released after the first edge. Data values are hexadecimal.

| Edge | Request | Queued words after edge, oldest first | `data_out` | `empty` |
|---:|---|---|---|---:|
| 1 | Reset | — | `00000000` | 1 |
| 2 | Write `AA` | AA | `00000000` | 0 |
| 3 | Write `BB` | AA, BB | `00000000` | 0 |
| 4 | Read and write `CC` | BB, CC | `000000AA` | 0 |
| 5 | Read | CC | `000000BB` | 0 |
| 6 | Read | — | `000000CC` | 1 |

On edge 6, the output contains the word just read while the empty flag indicates that the queue has no further words available.
