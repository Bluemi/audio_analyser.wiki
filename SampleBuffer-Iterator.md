## Iterator

To iterate fast over an SampleBuffer you can use an Iterator.

Example:
```c++
// get Iterator and iterate as long as end is not reached
for (analyser::SampleBuffer::Iterator it = buffer.begin(); it != buffer.end(); ++it) {
    // get subsample
    float subsample = it.get_subsample(analyser::StereoChannel::LEFT);

    // or change the subsample
    it.set_subsample(analyser::StereoChannel::LEFT, 0.3f);
}
```

The `set_subsample()`-function modifies the samples in the SampleBuffer.

## Create an Iterator

To get an Iterator from an SampleBuffer:

```c++
// get Iterator pointing to the begin of the buffers samples
analyser::SampleBuffer::Iterator iterator = buffer.begin();

// get Iterator begining at second 20
iterator = buffer.get_iterator_at_second(20.f);
// or
analyser::Time time = buffer.seconds_to_time(20.f);
iterator = buffer.get_iterator_at(time);

// get an Iterator pointing to the end
iterator = buffer.end();
// note that accessing elements of an end iterator will result in undefined behaviour

// You can copy Iterators
analyser::SampleBuffer::Iterator iterator_copy1(iterator);
// or 
analyser::SampleBuffer::Iterator iterator_copy2 = iterator;
```

## Accessing Samples / Subsamples with Iterators

### Get a Subsample

You can access subsamples directly with:

```c++
float subsample = iterator.get_subsample(analyser::StereoChannel::LEFT);
```

### Get a Sample

To get a Sample from an Iterator you can use `*iterator`:

```c++
// get a Sample from an Iterator
analyser::Sample sample = *iterator;
```

See [Sample](./Sample)-Documentation for more information about Samples.

### Don't set *iterator

Note that you **cannot** do the following:

```c++
analyser::Sample sample;
*iterator = sample; // ERROR: Does not compile
```

The `iterator::operator*()` creates and returns a Sample Object not a Reference, so you can't overwrite its value.

### iterator->

With `iterator->...()` you can directly call functions of the sample:

```c++
float subsample;
iterator->get_subsample(analyser::StereoChannel::LEFT, &subsample);

// same as:
float subsample;
analyser::Sample sample = *iterator;
sample.get_subsample(analyser::StereoChannel::LEFT, &subsample);
```

## Manipulating Iterators

SampleBuffer::Iterator is a random-access-iterator. You can use overloaded operators to manipulate this Iterator:

```c++
// let the Iterator point to the next Sample
iterator++; // Returns the current Sample
// or
++iterator; // Returns the next Sample

// let the Iterator point to the previous Sample
iterator--; // Returns the current Sample
// or
--iterator; // Returns the previous Sample
```

Or change the Iterator position by more than one:

```c++
// change the position of the iterator
iterator += 2;
iterator -= 3;
```

Or leave the Iterator itself unchanged and work with offsets:

```c++
(iterator + 2).get_subsample(...);
Sample sample = *(iterator - 3);
```

## Comparing Iterators

You can compare Iterators with following operations:

### Check for equality / unequality

```c++
if (iterator1 == iterator2)
    std::cout << "iterators are equal" << std::endl;

if (iterator1 != iterator2)
    std::cout << "iterators are not equal" << std::endl;
```

### Comparing Iterators

You are also able to check which Iterator has iterated further:

```c++
if (iterator1 < iterator2) { std::cout << "iterator1 < iterator2" << std::endl; }
if (iterator1 > iterator2) { std::cout << "iterator1 > iterator2" << std::endl; }
if (iterator1 <= iterator2) { std::cout << "iterator1 <= iterator2" << std::endl; }
if (iterator1 >= iterator2) { std::cout << "iterator1 >= iterator2" << std::endl; }
```

## Getting Samples from deleted buffer

Be aware that getting samples from an Iterator pointing to a buffer that is deleted, will result in undefined behaviour.

```c++
// create buffer
analyser::SampleBuffer::Iterator iterator;
{
    // create buffer
    analyser::SampleBuffer buffer;
    if (analyser::load_from_file("path/to/file.wav", &buffer))
    {
        iterator = buffer.begin();
    }

    // buffer will be deleted here. -----
}

// ERROR: this will result in undefined behaviour
std::cout << iterator.get_subsample(analyser::StereoChannel::LEFT) << std::endl;
```

The iterator doesn't allocate new memory for it's samples but borrows the samples of the creating buffer. That's why accessing elements of an iterator whose buffer has been deleted will result in undefined behaviour.