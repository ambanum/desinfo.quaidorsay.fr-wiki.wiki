# Detection tools

## Twitter

### 1. Botometer

* **By whom ?**

[Botometer](https://botometer.iuni.iu.edu/#!/) (formerly known as BotOrNot)  was created by the Observatory on Social Media [(OSoMe)](https://osome.iuni.iu.edu/), a joint project of the Network Science Institute (IUNI) and the Center for Complex Networks and Systems Research (CNetS) at Indiana University. The goal of the observatory is to study and analyze how information is spread on online social media. Botometer is but one of the tools of the OSoMe. The contributors to Botometer are Clayton A Davis, Onur Varol, Kaicheng Yang, Emilio Ferrara, Alessandro Flammini and Filippo Menczer.

* **What ?** 

Botometer is a **machine learning algorithm**, which means that it has been trained to determine the probability of an account being genuinely human or bot-like and classify said account on the basis of "tens of thousands of labeled examples". 

Botometer has its own an application programming interface (API) to allow users to directly check the account of their choice. It uses Twitter's API to find information related to the account and its activity (public profile, public tweets and mentions) and then "_extracts about 1,200 features to characterize the account's profile, friends, social network structure, temporal activity patterns, language, and sentiment_" before computing them.

The tool then offers a score "_based on how likely the account is to be a bot_". This score goes from 0 to 5 ; the higher the score, the more likely it is for the user of the account to be a bot. A score at 2.5 or around indicates uncertainty as to the nature of the account.  The score can be expanded into several more detailed sets of scores, some of them using only language-independent features.

One can also find what is called the "**Complete Automation Probability (CAP)**", that is to say the "probability, according to [Botometer's] models, that [an] account is completely automated, i.e., a bot". The CAP is calculated based on  the estimated overall prevalence of bots, taking into account the fact that humans are much more numerous than bots. It is therefore possible to find an account with a high score but a low CAP. 

For more technical information as to its functioning please [click here](https://botometer.iuni.iu.edu/#!/publications).

* **What for ?** 

The main goal of the tool is to allow for the determination of the authenticity of the nature of Twitter accounts as accurately as possible.

* **For whom ?**  

In order to use Botometer, one needs to authentify oneself. Indeed, it heavily relies on Twitter's API, which requires a logged-in Twitter account. Moreover, one needs to grant the tool permissions to "_fetch user profiles and activity_" and allow users to block or unfollow users among their own followers and followees through Botometer.

* **Additional information**   

The only data stored by Botometer is "_the account's ID, scores, and any feedback optionally provided by the user_". 
It is not possible for Botometer to make requests on behalf of a user after this user has left the site. However, granting permission to Botometer to block or unfollow users enables posting and profile updates. 






- Le plus commun, avec une API : Botometer, https://botometer.iuni.iu.edu/
- Bots qui exposent Botometer sur Twitter : @probabot_, @StattoBot
- Avec deux modes (90k avec 93% fiabilité / 15 min ou 180 avec 91% fiabilité / 15 min) : https://tweetbotornot.mikewk.com
- Extension navigateur qui recouvre les tweets de bots pour un compte perso : https://github.com/lambtron/botson-extension / http://botson.net
- Au Brésil, projet récent bien soutenu : https://pegabot.com.br. Source : https://github.com/AppCivico/spottingbot.
- DeBot : https://www.cs.unm.edu/~chavoshi/debot/. Propriétaire, refuse d'ouvrir le code source "because the method has been patented".
- Projets d'étudiants : https://github.com/jubins/MachineLearning-Detecting-Twitter-Bots, https://github.com/alexander-hamme/Twitter_Bot_Detector, https://github.com/eldinsahbaz/TwitterBotDetection
- Datasets : https://botometer.iuni.iu.edu/bot-repository/datasets.html, https://github.com/eldinsahbaz/TwitterBotDetection/tree/master/DataSet

### API Twitter

- Permet de block/mute/report.
- Permet d'obtenir les trends autour d'un point géographique.
- Niveau enterprise : permet de suivre les favs / RT / commentaires des tweets publics.
- Si cela rend des informations disponibles à des entités gouvernementales, il faut le signaler et il y a une revue manuelle.

## Reddit

- https://github.com/Sam-DevZ/BotDetection-Algorithm
