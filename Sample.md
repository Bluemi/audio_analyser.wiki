# Samples

#### Get a Sample

To get a [Sample](./Glosar "See Glosar for Sample Definition") from an AudioBuffer `buffer` do:

```c++
size_t sample_index = 42;
analyser::Sample sample;
buffer.get_sample(sample_index, &sample);
```
If you would like to get the Sample at second 50.4 you could also use:
```c++
analyser::Time time = buffer.seconds_to_time(50.4);
analyser::Sample sample;
buffer.get_sample_at(time, &sample);
```
#### Is this Sample valid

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

A sample will be empty, if the requested Sample is out of the scope of the AudioBuffer (for example if you try to access the 40 second of a Buffer, but the loaded wav File was only 30 seconds long).

## Subsamples

#### Get a SubSample

You can access a [SubSample](./Glosar "See Glosar for SubSample Definition") from a Sample by calling:

```c++
// define which channel you want to access
unsigned int channel_number = analyser::StereoChannel::LEFT; // analyser::StereoChannel::LEFT == 0

// get subsample
float subsample;
sample.get_subsample(channel_number, &subsample);
```

The channel_number argument specifies the channel of the the subsample.
If the sample is empty `sample.get_subsample()` will always result in NAN.

#### Is this SubSample valid

You can check if this was a valid Channel by checking the return value:

```c++
float subsample;

// check the subsample
if (sample.get_subsample(analyser::StereoChannel::LEFT, &subsample)) {
    // Everything Ok. You can use this subsample.
} else {
    // ERROR: subsample is NAN.
}

// or check it later with
if (isnan(subsample)) {
    // sample is NAN.
} else {
    // Everything Ok. You can use this subsample.
}
```

## Short Form

```c++
// Time where to get the sample
analyser::Time time = buffer.seconds_to_time(42.0); 

// the subsample
float subsample;

// or use buffer.get_channel_of_sample(sample_index, &subsample) instead of buffer.get_channel_of_sample_at(...)
if (buffer.get_subsample_at(time, analyser::StereoChannel::LEFT, &subsample)) {
    // subsample is valid here
    std::cout << "subsample=" << subsample << std::endl;
} else {
    // ERROR: Something went wrong.
}
```

## Example

This code takes the sample positioned at 42 seconds from a buffer and takes from this sample the right Channel:

```c++
// Time where to get the sample
analyser::Time time = buffer.seconds_to_time(42.0); 

// get the sample
analyser::Sample sample;

if (buffer.get_sample_at(time, &sample)) {
    float subsample;
    if (sample.get_channel(analyser::StereoChannel::RIGHT)) {
        // subsample is valid here
        std::cout << "subsample=" << subsample << std::endl;
    } else {
        // ERROR: Channel was probably out of range.
    }
} else {
    // ERROR: Time was probably longer than the duration of the buffer.
}
```

## Iterator

To iterate fast over an AudioBuffer you can use an iterator:

```c++
// get iterator pointing to the begin of the buffers samples
analyser::AudioBuffer::Iterator iterator = buffer.begin();
```

To iterate over all Samples you can do:

```c++
// get iterator and iterate as long as end is not reached
for (auto iterator = buffer.begin(); iterator != buffer.end(); ++iter) {
    // get subsample direkt without creating a hole Sample.
    /* results in undefined behaviour if the iterator has iterated over the 
     * end of the buffer, the iterator was initialized incorrect or if the 
     * channel argument is higher or equal to the number_of_channels of
     * the iterators current sample.
     */
    float subsample = iterator.get_subsample(analyser::StereoChannel::LEFT);
    std::cout << "subsample = " << subsample << std::endl;
}

// or

// get iterator and iterate as long as end is not reached
for (auto iterator = buffer.begin(); iterator != buffer.end(); ++iter) {
    float subsample;
    // with iterator->...() you can call functions of the iterators current Sample
    if (iterator->get_subsample(analyser::StereoChannel::LEFT, &subsample)) {
        std::cout << "subsample = " << subsample << std::endl;
    }
}

// or 

// get iterator and iterate as long as end is not reached
for (auto iterator = buffer.begin(); iterator != buffer.end(); ++iter) {
    analyser::Sample sample = *iterator;
    float subsample;
    if (sample.get_subsample(analyser::StereoChannel::LEFT, &subsample)) {
        std::cout << "subsample = " << subsample << std::endl;
    }
}
```

#### Comparing / Operating with Iterators

You can compare iterators and use other overloaded operators.

```c++
// create different iterators
analyser::AudioBuffer::Iterator iterator1 = buffer.begin();
analyser::AudioBuffer::Iterator iterator2 = buffer.begin();

// check equality. Operators <, >, <=, >= can also be used
assert(iterator1 == iterator2);

// you can add offsets to iterators and check unequality
assert((iterator1 + 2) != iterator2);

// you can change the iterator position by integers
iterator1 += buffer.get_number_of_samples(); // iterator1 shows to end

// you can change an iterator position to out of bounds
// *iterator1 would result in undefined behaviour
iterator1 += 5;

// two iterators which are out of bounds are equal
assert(iterator1 == buffer.end());
```

#### Getting Samples from deleted buffer

Be aware that getting samples from an iterator pointing to an buffer that is deleted, will result in undefined behaviour.

```c++
// create buffer
analyser::AudioBuffer::Iterator iterator;
{
    // create buffer
    analyser::AudioBuffer buffer;
    if (analyser::load_from_file("path/to/file.wav", &buffer))
    {
        iterator = buffer.begin();
    }

    // buffer will be deleted here. -----
}

// ERROR: this will result in undefined behaviour
std::cout << iterator.get_subsample(analyser::StereoChannel::LEFT) << std::endl;
```