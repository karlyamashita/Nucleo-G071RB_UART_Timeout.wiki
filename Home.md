Welcome to the Nucleo-G071RB_UART_Timeout wiki!

This project will show you how to use the TimerCallback driver to start a timer when you send a message to another UART device. If the device doesn't respond within a designated time, then the callback is called. In the callback `UART_ResponseFailed`, the user can do whatever is necessary for their needs. But for this demo, I'm just writing a failed message. This is non-blocking so you can do other tasks while waiting for a reply. This was ported from a TI project but can be used on many other microcontrollers.

* The Blue push button has debounce routine before it sends an inquiry `are you there?`. 
   * At the same time, a timer is started to count down from 5.
* I'm using Docklight to receive the message `are you there?` which I am looking for that message in the receive sequence. If I get a match, I will send `hello` back. 
   * The STM32 will receive the `hello` and stop the count down timer. It'll reply with a `Good` message.
* If you uncheck the `Receive Sequence` checkbox then no response is sent. 
   * At this point, the STM32 will start printing a count down and if reaches 0, will print `Failed to  get reply`.


***

* This is the console of messages when the Receive Sequence does not reply back in time. The push button is pressed and the first message `are you there?` is sent. You can see it count down, and then send a failed message.<br>
<img width="891" height="343" alt="Image" src="https://github.com/user-attachments/assets/d0b26e8c-07e7-4d04-a421-94ebcb8c1dae" />

* This is the console of messages when the Receive Sequence replies back with `hello`. The STM32 stops the timer and replies with a `Good` message.
<img width="888" height="305" alt="Image" src="https://github.com/user-attachments/assets/fe422bde-6cb0-4bbc-8cb8-cea46ccd196b" />
