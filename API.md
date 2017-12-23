# Audio Analyser - API

## create new AudioBuffer

To create an empty AudioBuffer just do:

```c++
analyser::AudioBuffer buffer;
```
To fill this buffer with samples do:
```c++
analyser::AudioBuffer::load_from_file("path/to/file.wav", &buffer)
```
You can check if loading was successful by looking for the return value of `AudioBuffer::load_from_file()`:
```c++
if (analyser::AudioBuffer::load_from_file("path/to/file.wav", &buffer)) {
    // Everything ok. Let's do some cool stuff with this buffer
} else {
    // ERROR: couldn't load file path/to/file.wav
}
```
if you want to check whether the buffer was loaded successfully later in code, you can find it out by calling `buffer.is_empty()`:
```c++
if (buffer.is_empty()) {
    // buffer is not filled with samples. I should load some.
} else {
    // buffer is filled with data. I can work with this buffer.
}
```

## AudioBuffer Properties
```c++
// prints the samplerate of the loaded buffer
std::cout << buffer.get_samplerate() << std::endl;

// prints the number of channels of the loaded buffer (for example '2' for stereo)
std::cout << buffer.get_number_of_channels() << std::endl;

// prints whether the buffer is filled with data or not
std::cout << buffer.is_empty() << std::endl;

// prints the duration of the loaded audio file in seconds
std::cout << buffer.get_duration().get_seconds() << std::endl;
```