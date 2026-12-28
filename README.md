# Philosophers

A solution in C to the dining philosophers problem, using one thread per philosopher and one mutex per fork.

Built as part of the 42 curriculum at 1337 School.

## The problem

Philosophers sit around a table with one fork between each pair of neighbours. Each one repeats the same cycle: think, eat, sleep. Eating takes two forks, so neighbours cannot eat at the same time. A philosopher who waits too long without eating dies, and the simulation stops.

The challenge is to share the forks without deadlocks or data races, and to report a death on time.

## Getting started

You need a C compiler and `make`.

```bash
git clone https://github.com/ELMO-KH/philo.git
cd philo
make
./philo 5 800 200 200 7
```

## Usage

```text
./philo number_of_philosophers time_to_die time_to_eat time_to_sleep [meals]
```

| Argument | Meaning |
| --- | --- |
| `number_of_philosophers` | Number of philosophers, and of forks |
| `time_to_die` | Longest time without eating before death, in milliseconds |
| `time_to_eat` | Time spent eating, in milliseconds |
| `time_to_sleep` | Time spent sleeping, in milliseconds |
| `meals` | Optional. Stops once every philosopher has eaten this many times |

All values must be positive whole numbers. Otherwise the program exits with status 1.

### Examples

| Command | Result |
| --- | --- |
| `./philo 1 800 200 200` | The only philosopher has one fork, cannot eat, and dies at 800 ms |
| `./philo 4 310 200 100` | A philosopher dies |
| `./philo 4 410 200 200` | Nobody dies, so it runs until you press `Ctrl-C` |
| `./philo 5 800 200 200 7` | Stops after everyone has eaten 7 times |

Each output line gives the time in milliseconds, the philosopher's number and the action:

```text
0 2 has taken a fork
0 2 has taken a fork
0 2 is eating
200 2 is sleeping
```

When everyone has eaten enough, the program prints `safi lfalasifa chab3o`, Moroccan Darija for "that's it, the philosophers are full".

## How it works

- **Avoiding deadlock:** even-numbered philosophers take their left fork first, odd-numbered ones their right fork first. They never all hold one fork while waiting for another.
- **Detecting death:** a separate monitor thread checks about every millisecond when each philosopher last ate.
- **Preventing data races:** mutexes protect the forks, the meal times and counts, the stop flag and the output.

## Project structure

```text
.
├── main.c        Argument parsing, setup and thread creation
├── routine.c     The think, eat, sleep cycle
├── Hawk_eye.c    The monitor thread
├── utils.c       Time and input helpers
├── utils01.c     Fork, output and cleanup helpers
├── ft_atoi.c     String to integer conversion
└── philo.h       Shared types and prototypes
```

## Author

[Elmostafa Khartiti](https://github.com/ELMO-KH)
