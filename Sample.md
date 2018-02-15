## Get a Sample

To get a [Sample](./Glosar "See Glosar for Sample Definition") from an SampleBuffer `buffer` do:

```c++
size_t sample_index = 42;
analyser::Sample sample;
buffer.get_sample(sample_index, &sample);
```

For other options about getting samples from an SampleBuffer see [here](./SampleBuffer#sample-access "SampleBuffer").

### Is this Sample valid

You can check if there was a valid sample at this position:

```c++
if (buffer.get_sample(sample_index, &sample)) {
    // Everything Ok. You can use this sample
} else {
    // ERROR: sample is empty
}

// or check it later with
if (sample.is_empty()) {
    // sample is empty. sample.get_subsample() will always result in NAN.
} else {
    // Everything Ok. You can get subsamples of this sample.
}
```

A sample will be empty, if the requested Sample is out of the scope of the SampleBuffer (for example if you try to access the 40 second of a Buffer, but the loaded wav File was only 30 seconds long).

## Get a Subsample

You can access a [SubSample](./Glosar "See Glosar for SubSample Definition") from a Sample by calling:

```c++
// define which channel you want to access
unsigned int channel_number = analyser::StereoChannel::LEFT; // analyser::StereoChannel::LEFT == 0

// get subsample
float subsample;
if (sample.get_subsample(channel_number, &subsample)) {
    // subsample is valid
} else {
    // subsample is invalid
}
```

The channel_number argument specifies the channel of the the subsample.
If the sample is empty, `sample.get_subsample()` will always result in subsample == NAN.

## Example

This code takes the sample positioned at 42 seconds from a buffer and takes from this sample the right Channel:

```c++
// Time where to get the sample
analyser::Time time = buffer.seconds_to_time(42.0); 

// get the sample
analyser::Sample sample;

if (buffer.get_sample_at(time, &sample)) {
    float subsample;
    if (sample.get_subsample(analyser::StereoChannel::RIGHT, &subsample)) {
        // subsample is valid here
        std::cout << "subsample=" << subsample << std::endl;
    } else {
        // ERROR: Channel was probably out of range.
    }
} else {
    // ERROR: Time was probably longer than the duration of the buffer.
}
```
