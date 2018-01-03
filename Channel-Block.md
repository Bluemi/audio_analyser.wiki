A `Channel::Block` is a Part of an Audiosignal. It allocates its own memory and is meant to be manipulated.
By manipulating a block you don't change the samples in the Channel or the buffer.

### Getting a sample Block from a Channel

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

## Properties

### empty

You can check if this block is empty:

```c++
if (block.is_empty()) {
    // block is empty. Don't use it
} else {
    // block is filled with samples. You can use it.
}
```

### number_of_samples

A Block has no information about samplerate or time. It only contains the number of samples in this buffer:

```c++
size_t number_of_samples = block.get_number_of_samples();
```

## Getting subsamples

There are several functions to get subsamples out of a channel.

### Iterator

A block uses the `Channel::Iterator`.
You can find more information about `Channel::Iterator` [here](./channel-iterator). 

You can iterate over a block like this:

```c++
for (analyser::Channel::Iterator it = block.begin(); it != block.end(); ++it) {
    // get the subsample
    float subsample = *it;

    // or overwrite it
    *it = 2.f;
}
```

### Getting subsamples

You can get a subsample with:

```c++
size_t sample_number = 20;

// get the 20th sample
float subsample = block[sample_number];
```

This operator will not check against bounds. If you want to check against bounds you can use:

```c++
size_t sample_number = 20;

// create empty subsample
float subsample = 0.f;

// get subsample and check against bounds
if (block.get_subsample(sample_number, &subsample)) {
    // use the subsample here
} else {
    // subsample was out of bounds
}
```

### Get c-array

You can get the pointer pointing to the first subsample of the array of subsamples:

```c++
// get the pointer to the array of subsamples
float* samples = block.get_samples();
```

Note that `samples` would be nullptr if the block is empty.

## Manipulating samples of a Block

### Manipulating single Subsamples

You can use the `[]-operator` or the `set_subsample()`-function to alter the data in a Block.
The `[]-operator` will not check against bounds and will result in undefined behaviour if used out of bounds.
The `set_subsample()`-function will check against bounds:

```c++
// change the 5th sample to 0.2
block[5] = 0.2f;

if (block.set_subsample(5, 0.2f)) {
    // subsample changed
} else {
    // 5 out of bounds -> nothing changed
}
```

### manipulate()

You can use the `manipulate()`-function to alter each sample.
Given the following function:

```c++
void alter(float& subsample, size_t index, size_t number_of_samples)
{
    // interpolate between 0.f and 1.f
    subsample = index / (float) (number_of_subsamples-1);
}
```

You can call `manipulate()` like this:

```c++
block.manipulate(alter);
```

This will call the `alter()`-function for each sample. The arguments for alter are:

`float& subsample`: The subsample to read/write
`size_t index`: The index of this subsample
`size_t number_of_subsamples`: The number of all subsamples in this block

You can also use a Functor for the `manipulate()` argument. He needs to overload the `()-operator` with the same arguments as `alter()`.