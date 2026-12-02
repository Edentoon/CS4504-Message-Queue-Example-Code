# Message Queue Example Code

## Author
Eden Tesfaye

## Prerequisites/Limitations
Must be run on a linux machine.
msgq_send must be run first before msgq_recv is run, and they both need to be running continuously 
while messages are sent for the communication to work.

## Build Instructions
 
gcc -o msgq_send msgq_send.c
gcc -o msgq_recv msgq_recv.c

## Expected Output - msgq_send
message queue: ready to send messages
Enter lines of text, ^D to quit:
(user will enter their text until ^D)
message queue: done sending messages.

## Expected Output - msgq_recv
message queue: ready to receive messages.
(messages sent by msgq_send will be shown here)
message queue: done receiving messages.
 
