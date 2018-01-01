## Load an AudioBuffer

To create an empty AudioBuffer just do:

```c++
analyser::AudioBuffer buffer;
```

### Load samples from file

To fill this buffer with samples do:

```c++
analyser::AudioBuffer::load_from_file("path/to/file.wav", &buffer)
```

You can check if loading was successful by looking for the return value of `AudioBuffer::load_from_file()`:

```c++
if (analyser::AudioBuffer::load_from_file("path/to/file.wav", &buffer)) {
    // Everything ok. Let's do some cool stuff with this buffer
} else {
    // ERROR: couldn't load file path/to/file.wav
}
```

if you want to check whether the buffer was loaded successfully later in code, you can find it out by calling `buffer.is_empty()`:

```c++
if (buffer.is_empty()) {
    // buffer is not filled with samples. I should load some.
} else {
    // buffer is filled with data. I can work with this buffer.
}
```

### Copy AudioBuffer

You can use copy constructor:

```c++
analyser::AudioBuffer buffer_copy(buffer);
```

This will not allocate new memory. Changes made to `buffer`s samples are also applied to the samples of `buffer_copy` and vice versa.

To create a new AudioBuffer with independent memory you can use `clone()`:

```c++
analyser::AudioBuffer buffer_clone = buffer.clone();
``` 

## AudioBuffer Properties
```c++
// get the samplerate of the loaded buffer
unsigned int samplerate = buffer.get_samplerate();

// get the number of channels of the loaded buffer (for example '2' for stereo)
unsigned int number_of_channels buffer.get_number_of_channels();

// get whether the buffer is filled with data or not
bool empty = buffer.is_empty();

// get the duration of the loaded audio file in seconds
analyser::Time time = buffer.get_duration();
double seconds = time.get_seconds();
```

## AudioBuffer - Time

You can use an AudioBuffer to translate a *number of samples* or a *number of seconds* into a [Time](./Time):

```c++
analyser::Time time = buffer.number_of_samples_to_time(5);

analyser::Time time = buffer.seconds_to_time(20.f);
```

The buffer uses his own samplerate to convert a number of seconds into a Time.

## AudioBuffer - Sample Access

### Iterator

If you want to iterate over an AudioBuffer:

```c++
for (analyser::AudioBuffer::Iterator it = buffer.begin(); it != buffer.end(); ++it) {
    // get subsample
    float subsample = it.get_subsample(analyser::StereoChannel::LEFT);
}
```

For more information about `AudioBuffer::Iterators` see [here](./AudioBuffer-Iterator).

### getting Samples

To get a sample of an AudioBuffer after 25.2 seconds do:

```c++
analyser::Sample sample;
if (buffer.get_sample_at(buffer.seconds_to_time(25.2), &sample)) {
    // sample is valid
} else {
    // sample is invalid
}
```

You could get the fifth sample by calling:

```c++
analyser::Sample sample;
buffer.get_sample_at(buffer.number_of_samples_to_time(5), &sample);

// or simpler:

buffer.get_sample(5, &sample);
```

### getting Subsamples

You can directly get a subsamples from an AudioBuffer:

```c++
analyser::Time time = buffer.seconds_to_time(25.0)
float subsample = 0.f;
if (buffer.get_subsample_at(time, analyser::StereoChannel::LEFT, &subsample)) {
    // subsample is valid
} else {
    // subsample is invalid
}
```

For further instructions about Subsample Access look at [Sample](./Sample).

## Channel Access

You can get a single Channel from an AudioBuffer:

```c++
// create an empty Channel
analyser::Channel channel;

// load samples for this channel
buffer.get_channel(analyser::StereoChannel::LEFT, &channel);
```

This Channel will allocate new memory for his own samples.

For more information about `analyser::Channel` see [here](./Channel).