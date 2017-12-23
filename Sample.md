# Samples

To get a [Sample](./Glosar "See Glosar for Sample Definition") from an AudioBuffer `buffer` do:

```c++
size_t sample_index = 42;
analyser::Sample sample = buffer.get_sample(sample_index);
// or
analyser::Sample sample = buffer.get_sample_at(buffer.number_of_samples_to_time(sample_index));
```

You can access a [SubSample](./Glosar "See Glosar for SubSample Definition") from a Sample by calling:

```c++
unsigned int channel_number = analyser::StereoChannel::LEFT; // == 0
float subsample = sample.get_channel(channel_number);
```

The channel_number argument specifies the channel of the the subsample.

### Example

This code takes the sample positioned at 42 seconds from a buffer and takes from this sample the right Channel:

```c++
// Time where to get the sample
analyser::Time time = buffer.seconds_to_time(42.0); 

// get the sample
analyser::Sample sample = buffer.get_sample_at(time);

// get the right subsample
std::cout << sample.get_subsample(analyser::StereoChannel::RIGHT) << std::endl;
```