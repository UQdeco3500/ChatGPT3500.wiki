# Week10 - Week12

## Week 10
This week we started with a second user test (User evaluation) based on the mid-prototype to summarise and update our design. After this work, the team started to prepare for the final high-fidelity prototype, and by the end of the week we had finished collecting the pre-production materials (text descriptions of the products in the app, pictures).<br>
## User test (User evaluation)
### test results:
We found three participants to do the user evaluation of our mid-fidelity prototype mentioned above. We used Think Aloud method to ask users click each of the buttons to view through different pages and record their impressions and feedback of our current prototype using Miro board. The results are shown below.<br>
![user evaluation results](https://github.com/UQdeco3500/ChatGPT3500/blob/488cf0f67cc402fb11263f20742c98720edb92cc/image/mid-user%20test.png)
### New design implications
From the think aloud user test, we found that users are somewhat clear about what our application is about. For example, they could understand that our app allows user to use group order to purchase healthy food in cheaper ways, and they think the overall design style of our interfaces is comfortable. However, there are some features in the prototype that causes confusion from the participants. For example, users are not understanding ‘find health’ in the map interfaces, and they are not understanding how to join group order as there are no detailed page to demonstrate this interaction process.<br>
Based on the user test and findings, we have drawn a few design implications:
1. Change terms easier for user to understand.
1. Show delivery status
1. Change map title "find health" - " find healthy restaurant"
1. Add function of selecting preferable materials in box.
1. Make group order function clearer.
In future progress, there are also some possibilities for us to improve the prototype, includes:<br>
1. Research function that allows user to find their food directly
1. New features in the map page to make it compatible with existing apps on the internet.
### New iterated mid-fidelity prototype
Based on the user tests and design implications summarised last week, we iterated the mid-fidelity prototype and improve it.<br>
detailed in [mid-prototype](https://github.com/UQdeco3500/ChatGPT3500/wiki/Team-Work#mid-prototype)
## Assets Finding
Firstly, since our app mainly allow users to buy healthy food product together with other users or individually, we absolutely need various assets to show the detail of each food product.<br>
We found the Mediterranean diet among many healthy diets as the main healthy plan of our app, and we found each asset based on what is included in a Mediterranean diet. For example, as images shown below, almond is a kind of raw food material that could be included in Mediterranean diet, so we found the royalty free image of almond and using one simple sentence to describe the benefit of almond, and document all the references of our asset resources.<br> 
### Mediterranean diet
A factor to consider with heart disease is the link of dietary patterns to foods which cause inflammation. This is found in the typical western style, takeaway driven lifestyle. The Mediterranean diet works against this CVD causation, particularly with its fish intake being rich in Omega 3 fatty acids, which thin the blood and improves vessel elasticity. Likeliness of blood clots and blocking blood flow is therefore lowered considerably with these food choices, which is yet another benefit to the Mediterranean diet decreasing risk of CVD.<br>

The seminal study providing evidence for the benefits of the Mediterranean diet is the PREDIMED study, which is a randomised controlled trial on over 7000 individuals. This study showed that the Mediterranean diet can significantly reduce the incidence of cardiovascular disease events over a relatively long period of time.<br>

The new mediterranean diet pyramid has the same food categories but advocates for less carbs since modern life is more sedentary.The Mediterranean diet and the macrobiotic diet are both great for heart health, obesity, and chronic disease because of the large portions of food being healthy vegetables, fruits, nuts, seeds, and grains. <br>
### Example:
![Asset example](https://github.com/UQdeco3500/ChatGPT3500/blob/aa3560c95e5a4b3166692eb87110d852349007a1/image/Asset%20example.png)
### [All Asset](https://github.com/UQdeco3500/ChatGPT3500/tree/e01cf3cc62411f738d4f0c340d0e5dfd4c1cd1ad/asset)

## Week 11
This week, we iterated over the Mid-fidelity prototype again and basically implemented the code required for the project 

## Second Iteration
We conducted the final iteration of the prototype based on the feedback received from previous evaluations. 

1. Firstly, we changed the presentation of the restaurant interface. From the original big map to a restaurant list, clicking on the list will display the specific location of the restaurant. 

1. Secondly, we have added progress display for express delivery. Users can learn about the transportation status of the items they have purchased on the relevant pages. 

1. Thirdly, we have added a function to display the number of users who have already purchased in the item details interface. Through this function, users can have a clearer understanding of the current order consolidation situation 

<img src="https://github.com/UQdeco3500/ChatGPT3500/blob/c3c6aaaa708d9ec80b2126c1b27e336e96b4cc7a/image/Second%20Iteration%201.png" height="500" alt="Second Iteration 1" /> <img src="https://github.com/UQdeco3500/ChatGPT3500/blob/c3c6aaaa708d9ec80b2126c1b27e336e96b4cc7a/image/Second%20Iteration%202.png" height="500" alt="Second Iteration 2" /> <img src="https://github.com/UQdeco3500/ChatGPT3500/blob/c3c6aaaa708d9ec80b2126c1b27e336e96b4cc7a/image/Second%20Iteration%203.png" height="500" alt="Second Iteration 3" />

## Coding
This is a partial presentation of the HTML. We finished building the front-end framework based on the prototype diagram. We have implemented the three main features we expected to show:
### Three main function:
1. Users can view all the healthy diets offered by the app through the shopping page of the app and can add them to the shopping cart to place an order. <br>
**1. User can see which items the app have in the Shopping page:** <br>
<img src="https://github.com/UQdeco3500/ChatGPT3500/blob/d2204a1f9ade58b92e093653e4518440dfd2961c/image/shopping%20page.png" height="500" alt="Shopping page" /> <br>
**2. User can choose between two different oder options(individual or group):** <br>
<img src="https://github.com/UQdeco3500/ChatGPT3500/blob/d2204a1f9ade58b92e093653e4518440dfd2961c/image/item%20page.png" height="500" alt="item page" /> <br>
**3. The total pice will show in the cart page:** <br>
<img src="https://github.com/UQdeco3500/ChatGPT3500/blob/d2204a1f9ade58b92e093653e4518440dfd2961c/image/cart%20page.png" height="500" alt="Cart page" /> <br>
**4. The delivery page will show all oder progress:** <br>
<img src="https://github.com/UQdeco3500/ChatGPT3500/blob/d2204a1f9ade58b92e093653e4518440dfd2961c/image/delivery%20page.png" height="500" alt="Delivery page" /> <br>
2. the app can recommend cheap and healthy restaurants in the neighbourhood based on the user's location. <br>
**1. Restaurant page will show nearly restaurants:** <br>
<img src="https://github.com/UQdeco3500/ChatGPT3500/blob/a67619b0add396d69ffc9f57932660563cbb526b/image/restaurant%20page.png" height="500" alt="restaurant page" /> <br>
**2. Map page will show the exact location:** <br>
<img src="https://github.com/UQdeco3500/ChatGPT3500/blob/a67619b0add396d69ffc9f57932660563cbb526b/image/map%20page.png" height="500" alt="map page" /> <br>
3. Users can use the chat function provided by the app to share insights on healthy eating and ways to save money, as well as share the address of the restaurant to find like-minded people to dine with them. <br>
**1. Chat list will show all cost of living Group Chat:** <br>
<img src="https://github.com/UQdeco3500/ChatGPT3500/blob/ad094dad00bce497dcdf35995f00be80c6b2e0da/image/chat%20list.png" height="500" alt="chat list" /> <br>
**2. Users can share their money-saving experiences or find users who are looking for a group buy together in the group chat. There is also the possibility to find users who want to go to a restaurant together.** <br>
<img src="https://github.com/UQdeco3500/ChatGPT3500/blob/ad094dad00bce497dcdf35995f00be80c6b2e0da/image/chat%20page.png" height="500" alt="caht page" /> <br>

### Some HTML code:
<img src="https://github.com/UQdeco3500/ChatGPT3500/blob/54c33ddb29da28763fa98db85f37050608a67130/image/HTML%20code%20XD.png" width="700" />

## Week 12
## Poster:
We mainly display three aspects in the poster

1. Firstly, it is our problem space and target audience.

1. Secondly, we provided literature support and our own interviews and surveys, and the data obtained reflects that our target users indeed have relevant needs to be met. We also considered the functions and ethical considerations that the application should have, laying the foundation for subsequent high-fidelity prototypes and final products.

1. Finally, we presented the results of each iteration along the timeline, clearly explaining each change and improvement of the team.

<img src="https://github.com/UQdeco3500/ChatGPT3500/blob/b094475c9ce8777aa4cd37872a1917ad4943b9f3/image/poster.png" height="800" alt="poster" /> <br>
### [Download poster pdf file](https://github.com/UQdeco3500/ChatGPT3500/blob/main/tradeshow/3500%20poster.pdf)

## Powerpoint:
![Powerpoint page 1](https://github.com/UQdeco3500/ChatGPT3500/blob/63672aa3231a964a26c7284092beec4992876b95/image/PPT%201.png)
![Powerpoint page 2](https://github.com/UQdeco3500/ChatGPT3500/blob/63672aa3231a964a26c7284092beec4992876b95/image/PPT%202.png)
![Powerpoint page 3](https://github.com/UQdeco3500/ChatGPT3500/blob/63672aa3231a964a26c7284092beec4992876b95/image/PPT%203.png)
![Powerpoint page 4](https://github.com/UQdeco3500/ChatGPT3500/blob/63672aa3231a964a26c7284092beec4992876b95/image/PPT%204.png)
![Powerpoint page 5](https://github.com/UQdeco3500/ChatGPT3500/blob/63672aa3231a964a26c7284092beec4992876b95/image/PPT%205.png)
![Powerpoint page 6](https://github.com/UQdeco3500/ChatGPT3500/blob/63672aa3231a964a26c7284092beec4992876b95/image/PPT%206.png)
![Powerpoint page 7](https://github.com/UQdeco3500/ChatGPT3500/blob/63672aa3231a964a26c7284092beec4992876b95/image/PPT%207.png)

## Flyer:
<img src="https://github.com/UQdeco3500/ChatGPT3500/blob/62b65a3fe169aa5408bc6185f186c8f805e30219/tradeshow/flyer%201.jpg" alt="flyer 1" /> <br>
### [Flyer 1 link](https://github.com/UQdeco3500/ChatGPT3500/blob/62b65a3fe169aa5408bc6185f186c8f805e30219/tradeshow/flyer%201.jpg)
<img src="https://github.com/UQdeco3500/ChatGPT3500/blob/62b65a3fe169aa5408bc6185f186c8f805e30219/tradeshow/flyer%202.jpg" alt="flyer 2" /> <br>
### [Flyer 2 link](https://github.com/UQdeco3500/ChatGPT3500/blob/62b65a3fe169aa5408bc6185f186c8f805e30219/tradeshow/flyer%202.jpg)
