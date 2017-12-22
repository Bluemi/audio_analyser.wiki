# Time

In the Audio-Analyser Library there are three different ways to represent time.

## 1. FrameTime

FrameTime can be understood as a number of frames as size_t.

## 2. SecondsTime

SecondsTime can be understood as double representing seconds. So SecondsTime.getSeconds() == 2.5f would be two and a half second.

## 3. Time

You cannot convert a FrameTime into a SecondsTime without knowledge about the samplerate.
For example if you had a SecondsTime with value = 2.5f (means two and a half second) you had a FrameTime of 

number_of_frames = 2.5f * *samplerate*

Therefor the struct Time contains a samplerate and the number of frames.

```c++
struct Time {
    size_t frame_count;
    unsigned int framerate;
};