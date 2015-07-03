Welcome to the JChatServer wiki!

                                        ### Serverless chat client                               

## Objective

I aim to build a chat client that does not rely on a server and instead use the concept of Distributed Hash Table to find and authenticate users on the network.

## Introduction

In a regular chat client, a server manages the accounts and processes the messages between two users. This approach has pitfalls, such as the heavy load on the server to deal with traffic, and the case of security - how can anyone trust the server completely? 

In Serverless chat client, we employ a decentralized approach, no middleman, to make communication between two users possible. This provides many benefits including moving the responsibility of setting up the connection and transmitting messages down to the users involved. 

I propose to use the concept of distributed hash table (DHT) to augment the work of the server in setting up a connection between two users. This is similar to the workings of Bleep, Bittorrent’s Serverless and Anonymous Chat Client.

## Normal chat client

In a normal chat client, the basic process is as follows. Let us assume that a user A wants to chat to another user B. Then
A will send a request to a server, asking it to send a message to user B. 
Server verifies identity of user A, called authentication.  
If user A is valid, the server also checks if user B is valid. 
Once B is also verified as a valid user, the server sends the message to B. 

As we can see here, the server is required for communication between A and B. 

## Pitfalls of a normal chat client

A server is susceptible to heavy traffic and hence would require large infrastructure to manage one, thus increasing the costs
Confidentiality is not provided in case if the chat messages are not encrypted and observers could monitor the packet exchanges and determine who has logged in, even if they cannot determine the password
There is a window of opportunity where an adversary could monitor a conversation, capture a cookie sent by a logon server, and use it to impersonate the victim


Figure obtained from: http://engineering.bittorrent.com/2013/12/19/update-on-bittorrent-chat/

## Why Serverless chat client?

Doing away with server has been one of the biggest challenges. Now it is possible through the concept of Distributed Hash Table. The idea being that any client in a chat network can find any user in the network by asking it’s neighbours and can also authenticate the identity of a user. This enables the chat client to remain serverless, which brings in a number of advantages such as distributed load and increased security. 

### References

http://engineering.bittorrent.com/2013/12/19/update-on-bittorrent-chat/
http://en.wikipedia.org/wiki/Client%E2%80%93server_model#Comparison_with_peer-to-peer_architecture
https://www.gprt.ufpe.br/~rafael.antonello/articles/analysis/A%20Study%20of%20Internet%20Instant%20Messaging%20and%20Chat%20Protocols.pdf
https://torrentfreak.com/bleep-bittorrent-unveils-serverless-chat-client-140730/
http://en.wikipedia.org/wiki/Distributed_hash_table

