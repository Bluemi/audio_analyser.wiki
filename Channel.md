## Get a Channel from an SampleBuffer

```c++
// create a empty Channel
analyser::Channel channel;

// load samples in this Channel
if (buffer.get_channel(analyser::StereoChannel::LEFT, &channel)) {
    // channel was loaded successfully
} else {
    // channel was NOT loaded successfully
}
```

the `buffer.get_channel()`-Function will allocate new own memory for the Channel.

## Channel Properties

```c++
unsigned int samplerate = channel.get_samplerate();
size_t number_of_samples = channel.get_number_of_samples();
bool empty = channel.is_empty();
Time duration = channel.get_duration();
```

## Channel and Time

You can use an Channel to transform a *number_of_seconds* or a *number of samples* into a time:

```c++
Time time1 = channel.seconds_to_time(20.0);
Time time2 = channel.number_of_samples_to_time(234);
```

## Subsample Access

### Iterator

To iterator over an Channel:

```c++
for (analyser::Channel::Iterator iterator = channel.begin(); iterator != channel.end(); ++iterator) {
    // get subsample
    float subsample = *iterator;
    // set subsample
    *iterator = 0.f;
}
```

For more information about `Channel::Iterator` see [here](./Channel-Iterator).

### Direct Subsample Access

```c++
float subsample = 0.f;

// Accessing the 100th sample
analyser::Time time = channel.number_of_samples_to_time(100);

// load subsample
if (channel.get_subsample_at(time, &subsample)) {
    // subsample is valid here
} else {
    // subsample is not valid here
}
```

### Accessing sample Blocks

You can access a Block of subsamples:

```c++
// create empty block
analyser::Block block;

// start of block
analyser::Time start = channel.number_of_seconds_to_time(20.0);

// duration of block
analyser::Time duration = channel.number_of_seconds_to_time(10.0);

size_t number_of_subsamples_loaded = channel.get_block(start, duration, &block);
if (number_of_subsamples_loaded) {
    // block is valid here
    // number_of_subsamples_loaded samples are loaded
}
```

For more information about `Channel::Block` see [here](./Channel-Block).