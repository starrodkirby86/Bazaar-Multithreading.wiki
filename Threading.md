# Introduction
This page explains the thread functions that facilitate the market simulation. The thread functions are currently pretty primitive and lack much intelligent actions. It's up to people to make the logic and intelligence for the person threads and the like to better reflect smart marketing decisions.

## Person Thread
The Person Thread acts as the lifespan of a person visiting the market and making transactions during their session there. It begins by randomly generating a person, balance, and sellThreshold. Then, the person purchases a random product until they can't afford it. After that, the person makes 30 attempts to try selling their product before leaving the market.

## Change Pricing
The market will first give a small time delay, then request to take the mutex marketLock. From there, it'll change the price of a random product in the market.

## Putting it Together
Generate the person threads, then make 20 market price transactions. If real-time behavior operates correctly, then the times should more or less coincide with actual buy-sell actions occurring. This isn't perfect though, as the current logic has the customer continuously making sell attempts even though the price may not have updated.