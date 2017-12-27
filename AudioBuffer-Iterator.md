# AudioBuffer Iterator

## Iterator

To iterate fast over an AudioBuffer you can use an iterator.

Example:
```c++
// get iterator and iterate as long as end is not reached
for (auto iterator = buffer.begin(); iterator != buffer.end(); ++iter) {
    // get subsample
    float subsample = iterator.get_subsample(analyser::StereoChannel::LEFT);

    // print the subsample
    std::cout << "subsample = " << subsample << std::endl;
}
```

## Create an Iterator

To get an Iterator from an AudioBuffer:

```c++
// get iterator pointing to the begin of the buffers samples
analyser::AudioBuffer::Iterator iterator = buffer.begin();

// get iterator begining at second 20
iterator = buffer.get_iterator_at_second(20.f);
// or
analyser::Time time = buffer.seconds_to_time(20.f);
iterator = buffer.get_iterator_at(time);

// get an iterator pointing to the end
iterator = buffer.end();
// note that accessing elements of an end iterator will result in undefined behaviour

// You can copy iterators
analyser::AudioBuffer::Iterator iterator_copy1(iterator);
// or 
analyser::AudioBuffer::Iterator iterator_copy2 = iterator;
```

## Accessing Samples / Subsamples with Iterators

You can access subsamples directly with:

```c++
float subsample = iterator.get_subsample(analyser::StereoChannel::LEFT);
```

To get a Sample from an Iterator you can use `*iterator`:

```c++
// get a Sample from an iterator
analyser::Sample sample = *iterator;
```

With `iterator->...()` you can directly call functions of the sample:

```c++
float subsample;
iterator->get_subsample(analyser::StereoChannel::LEFT, &subsample);
```

See [Sample](./Sample)-Documentation for more information about Samples.

## Manipulating Iterators

AudioBuffer::Iterator is a random-access-iterator. You can use overloaded operators to manipulate this iterator:

```c++
// let the iterator point to the next Sample
iterator++; // Returns the current Sample
// or
++iterator; // Returns the next Sample

// let the iterator point to the previous Sample
iterator--; // Returns the current Sample
// or
--iterator; // Returns the previous Sample
```

Or change the iterator position by more than one:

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

You can compare Iterators with different operators:

#### Check for equality / unequality

```c++
if (iterator1 == iterator2)
    std::cout << "iterators are equal" << std::endl;

if (iterator1 != iterator2)
    std::cout << "iterators are not equal" << std::endl;
```

You are also able to check which iterator has iterated further:

```c++
if (iterator1 < iterator2) { std::cout << "iterator1 < iterator2" << std::endl; }
if (iterator1 > iterator2) { std::cout << "iterator1 > iterator2" << std::endl; }
if (iterator1 <= iterator2) { std::cout << "iterator1 <= iterator2" << std::endl; }
if (iterator1 >= iterator2) { std::cout << "iterator1 >= iterator2" << std::endl; }
```

## Getting Samples from deleted buffer

Be aware that getting samples from an iterator pointing to a buffer that is deleted, will result in undefined behaviour.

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