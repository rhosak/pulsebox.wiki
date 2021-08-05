# Elementary pulsebox events

![Illustration of a two-channel digital pattern with 'state change' and 'delay' events](images/events.svg)

Any multi-channel digital pulse sequence/pattern can be understood in terms of two elementary 'events':

## State change
Responsible for a change of the digital pin states, i.e. flipping pulsebox channels from HIGH to LOW or vice versa.
The change can occur on multiple channels simultaneously.

## Delay
A period of time during which the channel states remain constant.