## Iterator

To iterate fast over a Channel you can use a `Channel::Iterator`.

Example:
```c++
// get iterator and iterate as long as end is not reached
for (analyser::Channel::Iterator it = channel.begin(); it != channel.end(); ++it) {
    // get subsample
    float subsample = *it;
}
```

## Create an Iterator

To get an Iterator from a Channel:

```c++
// get iterator pointing to the begin of the channels samples
analyser::Channel::Iterator it = channel.begin();

// get iterator begining at sample 20
it = channel.get_iterator_at_sample(20);

// get an iterator pointing to the end
iterator = channel.end();
// note that accessing elements of an end iterator will result in undefined behaviour

// You can copy iterators
analyser::Channel::Iterator iterator_copy1(it);
// or 
analyser::Channel::Iterator iterator_copy2 = it;
```

## Accessing Subsamples with Iterators

You can access subsamples directly with:

```c++
float subsample = *iterator;
```

## Manipulating Iterators

analyser::Channel::Iterator is a random-access-iterator. You can use overloaded operators to manipulate this iterator:

```c++
// let the iterator point to the next Sample
iterator++; // Returns the current Subsample
// or
++iterator; // Returns the next Subsample

// let the iterator point to the previous Sample
iterator--; // Returns the current Subsample
// or
--iterator; // Returns the previous Subsample
```

Or change the iterator position by more than one:

```c++
// change the position of the iterator
iterator += 2;
iterator -= 3;
```

Or leave the Iterator itself unchanged and work with offsets:

```c++
float subsample = *(iterator - 3);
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

## Getting Samples from deleted channel

Be aware that getting samples from an iterator pointing to a channel that is deleted, will result in undefined behaviour.

```c++
// create channel
analyser::Channel::Iterator iterator;
{
    // create buffer
    analyser::Channel channel;
    if (buffer.get_channel(analyser::StereoChannel::LEFT, &channel)) {
        iterator = channel.begin();
    }

    // channel will be deleted here. -----
}

// ERROR: this will result in undefined behaviour
std::cout << *iterator;
```