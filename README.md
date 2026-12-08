# 3a.CREATION FOR ECHO CLIENT AND ECHO SERVER USING TCP SOCKETS
# AIM
To write a python program for creating Echo Client and Echo Server using TCP
Sockets Links.
## ALGORITHM:
1. Import the necessary modules in python
2. Create a socket connection to using the socket module.
3. Send message to the client and receive the message from the client using the Socket module in
 server .
4. Send and receive the message using the send function in socket.
## PROGRAM
server:
~~~
import socket
s = socket.socket()
s.bind(('localhost', 8002))
s.listen(5)
print("Server is waiting for connection...")
c, addr = s.accept()
while True:
    ClientMessage = c.recv(1024).decode()
    if not ClientMessage:
        break
    c.send(ClientMessage.encode())
c.close()
s.close()
~~~
client:
~~~
import socket
s = socket.socket()
s.connect(('localhost', 8002))
while True:
    msg = input("Client > ")
    if msg.lower() == "exit":
        break
    s.send(msg.encode())
    print("Server > ", s.recv(1024).decode())
s.close()
~~~
## OUPUT
<img width="1542" height="307" alt="image" src="https://github.com/user-attachments/assets/959788c3-cc07-4b67-8495-bc13c0506afb" />

## RESULT
Thus, the python program for creating Echo Client and Echo Server using TCP Sockets Links 
was successfully created and executed.
