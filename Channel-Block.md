# Channel::Block

A `Channel::Block` is a Part of an Audiosignal. It has a start position and a duration.

### Getting a sample Block from an Channel

You can access a Block of subsamples from a Channel:

```c++
// create empty block
analyser::Block block;

// start of block
analyser::Time start = channel.number_of_seconds_to_time(20.0);

// duration of block
analyser::Time duration = channel.number_of_seconds_to_time(10.0);

// number_of_subsamples_loaded will be the number of subsamples that could be loaded successfully.
// if no subsamples are loaded it will be 0.
size_t number_of_subsamples_loaded = channel.get_block(start, duration, &block);

// check if subsamples could be loaded
if (number_of_subsamples_loaded) {
    // block is valid here
    // number_of_subsamples_loaded samples are loaded
}
```