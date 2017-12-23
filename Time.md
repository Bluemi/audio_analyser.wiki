# Time

In the Audio-Analyser Library there are three different ways to represent time.

## 1. FrameTime

FrameTime can be understood as a number of frames as size_t.

## 2. SecondsTime

SecondsTime can be understood as double representing seconds. So SecondsTime.getSeconds() == 2.5f would be two and a half second.

## 3. Time

You cannot convert a FrameTime into a SecondsTime without knowledge about the samplerate.
For example if you had a SecondsTime with value = 2.5f (means two and a half second) you had a FrameTime of 

number_of_frames = 2.5f * *samplerate*

## Time - API

### create a Time instance

A Time object contains a `samplerate` and the `number of frames`. To create a new Time object you can use `from_number_of_samples()` or `from_seconds()`:

```c++
// create a Time instance with from_number_of_samples()
size_t number_of_samples = 1124550;
unsigned int samplerate = 44100;
analyser::time::Time t = analyser::time::from_number_of_samples(number_of_samples, samplerate);

// create a Time instance with from_seconds()
double seconds = 25.5;
analyser::time::Time t = analyser::time::from_seconds(seconds, samplerate);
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