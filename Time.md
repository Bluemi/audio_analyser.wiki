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