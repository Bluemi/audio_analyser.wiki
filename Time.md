You cannot convert a number of samples into seconds without knowledge about the samplerate.
For example 2.5 seconds match with the following number of samples

number_of_samples = 2.5 * *samplerate*

## Create a Time Instance

A Time object contains a `samplerate` and the `number_of_samples`. To create a new Time object you can use `from_number_of_samples()` or `from_seconds()`:

```c++
// create a Time instance with from_number_of_samples()
size_t number_of_samples = 1124550;
unsigned int samplerate = 44100;
analyser::Time t = analyser::Time::from_number_of_samples(number_of_samples, samplerate);

// create a Time instance with from_seconds()
double seconds = 25.5;
analyser::Time t = analyser::Time::from_seconds(seconds, samplerate);
```

## Time Properties

You can easily get the number of seconds, the number of samples or the samplerate from a time instance:

```c++
// get seconds
double s = t.get_seconds();

// get number of samples
size_t number_of_samples = t.get_number_of_samples();

// get samplerate
unsigned int samplerate = t.get_samplerate();
```

## Manipulation Time

You should not operate with times that have different samplerates.

### Change Time by seconds / number_of_samples

If you want to change a Time by `seconds` seconds or `number_of_samples` number of samples you can do:

```c++

// change by one second
double seconds = 1.0;
time = time.plus_seconds(seconds); // plus one second
time = time.minus_seconds(seconds); // minus one second

// change by 100 samples
size_t number_of_samples = 100;
time = time.plus_number_of_samples(number_of_samples); // plus 100 samples
time = time.minus_number_of_samples(number_of_sampels); // minus 100 samples
```

If you call a minus operation the resulting time will represent at least zero numbers of samples/seconds:

```c++
// this prints 0
std::cout << analyser::Time::from_seconds(10.0, 44100).minus_seconds(20.0).get_number_of_samples() << std::endl;
std::cout << analyser::Time::from_seconds(10.0, 44100).minus_seconds(20.0).get_seconds() << std::endl;
```

### Change Time with operators

To add or subtract a time to another time:

```c++
analyser::Time time1 = analyser::Time::from_seconds(1.0, 44100);
analyser::Time time2 = analyser::Time::from_seconds(2.0, 44100);

std::cout << (time1 + time2).get_seconds() << std::endl; // prints "3.0"
std::cout << (time1 - time2).get_seconds() << std::endl; // prints "0.0"!
```

As you can see, there is no time smaller than 0.

---

You can manipulate a time with the `+=` / `-=` operator:

```c++
time1 += time2; // will add time2 to time1
```

## Comparing Times

You can compare times by using the following operators:

```c++
if (time1 == time2) std::cout << "time1 == time2" << std::endl;
if (time1 == time2) std::cout << "time1 != time2" << std::endl;
if (time1 < time2) std::cout << "time1 < time2" << std::endl;
if (time1 > time2) std::cout << "time1 > time2" << std::endl;
if (time1 <= time2) std::cout << "time1 <= time2" << std::endl;
if (time1 >= time2) std::cout << "time1 >= time2" << std::endl;
```

Don't compare times with different samplerates. If you want to compare times with different samplerates ues something like:

```c++
if (time1.get_seconds() < time2.get_seconds()) std::cout << "time1 has fewer seconds than time2" << std::endl;
```