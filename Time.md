# Time

You cannot convert a number of samples into seconds without knowledge about the samplerate.
For example 2.5 seconds match with the following number of samples

number_of_samples = 2.5 * *samplerate*

## Time - API

### create a Time instance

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

### Time Properties

You can easily get the number of seconds and the number of samples and the samplerate from a time instance:

```c++
// get seconds
double s = t.get_seconds();

// get number of samples
size_t number_of_samples = t.get_number_of_samples();

// get samplerate
unsigned int samplerate = t.get_samplerate();
```