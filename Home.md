Welcome to the SearchBullet wiki!

# Introduction
This repository is the result of the individual work part of a course in the project: search by voice.
The project 'search by voice' was open to students from the Bauhaus Universität Weimar and supervised by [Johannes Kiesel](https://www.uni-weimar.de/de/medien/professuren/medieninformatik/webis/people/johannes-kiesel/) from the [Webis](https://www.uni-weimar.de/de/medien/professuren/medieninformatik/webis/home/) group.  

In advance the five students of the project developed two Amazon Alexa skills; involving one skill which tells Chuck Norris Jokes and one skill which uses the sentence completion engine [netspeak.org](http://www.netspeak.org/) devloped to complete phrases. During the development of these skills some shortcomings of the alexa skills kit limited the quality of our skills significantly. In particular is the speech to text recognition of the Amazon Alexa not good enough for some use cases ([including ours](https://forums.developer.amazon.com/questions/74154/terrible-text-recognition-in-custom-slot.html)).  

This is why I decided to explore the possibilities of the Google Home instead. My experience with Voice Assitants so far is that they are able to answer a [surprising amount of questions](https://searchengineland.com/google-home-amazon-echo-262438). However if the assistants do not know the answer to your question it is not possible to perform a normal web search instead and 'search by voice'. Searchbullet tries to bridge this gap until assistants can reliably answer everything. It allows to search on google.com or websites of the users choice and pushes the link of the search results with a push notification to the users smartphone. 

# Implementation
## Choice of Tools
Google calls their skills actions. And opposed to Alexa these actions are more of a separate assistant that the Google Home talks to and less of a skill that the Alexa acquires. Google Actions reply with a different voice than the default Google Home voice; they start and end with a beep and say 'Hi' and 'bye'. It is possible to build actions with the [Actions Sdk App](https://developers.google.com/actions/reference/nodejs/ActionsSdkApp) and with [Api.Ai](https://developers.google.com/actions/reference/nodejs/ApiAiApp) a toolkit which supports multiple Assistant toolkits and was acquired by Google. 
