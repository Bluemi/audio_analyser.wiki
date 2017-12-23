# Samples

To get a [Sample](./Glosar "See Glosar for Sample Definition") from an AudioBuffer `buffer` do:

```c++
size_t sample_index = 42;
analyser::Sample sample = buffer.get_sample(sample_index);
// or
analyser::Sample sample = buffer.get_sample_at(buffer.number_of_samples_to_time(sample_index));
```

