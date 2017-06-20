# Myfriend_2017 (寶貝甜心2017)

<p align="center">
  <img src="./fb/img/logo.jpg" width=256 height=256/>
</p> 

Abstract
---
In 2016, I use telegram API to build a simple girlfriend chatbot. The bot can send me a sticker to celebrate my birthday.
This year, I build another girlfriend chatbot based on facebook messenger API.
The girlfriend can take the simple conversation with me.
In the implementation, we use two usual conversation training data and one song lyrics training data to train the response generation model.
The whole stickers are collected over the telegram platform.  

Idea
---
>    Sentence 
> -> intent classification 
> -> seq2seq model generate response 
> -> split the responce by the '，' and send back to me
> -> send corresponding stickers by intent index with specific probability

<br/>

The idea is shown above. After I type the sentence, it will be sent to the localhost by the tunnel server. The intent prediction model is a RNN-based architecture. 
After the intent is determined, the seq2seq model is used to generate the response.  

Result
---
![](./fb/img/chat1.png)