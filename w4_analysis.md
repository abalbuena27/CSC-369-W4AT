For this week's analysis task, we are in charge of identiying potential irregular activity that indicated non-regular activy in the r/place canvas. Two major buckets of irregular activity I wanted to focus on were impossible pixel placements which included a user placing many pixexls in a certain amount of time that would mostly be imposibble. OPne example is a user realistically cannot place 40 pixels in a singel second. Another bucket of irregular activity is planned and coordinated placements by multiple users. 

Fast Pixel Placements, FPP, are instances where pixels many pixles would be placed in rapid succesion where it is very unlikley for a human person to accomplish this. This can lead to the assumption that the placements were done by a script/bot. Using SQL queries, I decide to first see the amount of "suspicious" users that had behaviors of placing pixels in short amounts of time and that were physically very far from eachotehr. Using a table, I was able to see that there were about 1084 suspicious users that fit the behaviorr of placing pixels very far fropm eachother under a second. To further confirm this, I decided to use a histogram to show this behavior in pixels per seconds. 
![alt text](image.png)

From the histogram, we can see that there is a small minority of users that fit this behavior and should be further investigated. 

Coordinated Pixel Placements is also another bucket to analyze. With such freedom of choice in this boig canvas, it was expected to have groups of users to come together and place pixels together. I decided to analyze this forst by the most popular regions of the canvas which is shwon in the heatmap below

![alt text](image-1.png)

We can see that there are many popular pixel locations but the most popular is located in the bottom left corner. 
I now wanted to see the most popular image made in this area. Using the following graph below, we can see that the French flag was the most common image produced in this area. This could suggest the collaborative work from many users ti make sure this image was left unchanged from griefers or rival user who wanted to take their space.

![alt text](image-3.png)

