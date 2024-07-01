# **Overview**

Technological breakthroughs have revolutionized the entire world into what, at present, is called the information age. One of the most important things about this age is that internet technologies are used in all areas of life and business to get the most out of them. Because of this, a lot of digital information is spread out all over the web, and the vast majority of it is open to the public.

Our digital society is growing all the time, and as it does, it makes a lot of data, which is the basis for many kinds of intelligence. The difficulty is that the more data there is, the more time it takes to search through it all. That is where OSINT comes in and becomes an invaluable asset to any organization.

Open-Source Intelligence (OSINT) is a type of threat intelligence in which a company can gather information about its security concerns from a wide range of sources. These sources can include social media websites, e-commerce sites, and even on-the-ground research by security experts.

The first step in a penetration test or a red team activity is to collect as much information as possible about the target. In general, gathering intelligence starts with getting information from sources that anyone can see. This is called open-source intelligence, or OSINT. To give you an example, the prevalence of social media activity has made OSINT more accessible. Therefore, the attacker can easily collect the required data+ for profile evaluation.

In this blog, we will define OSINT and take a look at how different actors can use OSINT to support intelligence needs in various situations.

## **What exactly is OSINT?** 

OSINT, which stands for “open-source intelligence,” is information that anyone can legally get from sources that are free or public. This information is obtained without violating intellectual property regulations.

OSINT takes advantage of different resources and is not just confined to online data. For instance, physical publications such as books, or any form of media such as TV or radio broadcasts, are all considered OSINT sources. As a result of digitization, a lot of OSINT information now comes from online sources. However, OSINT resources are not confined to online data. OSINT sources include, for example, physical publications, books, and any kind of media, like TV or radio broadcasts.

Do not restrict your search to typical search engines such as Bing, Yahoo, or Google while conducting OSINT. These search engines only search the surface web, which accounts for only 4% of all available web content; the rest is hidden deep in the bottom layers and requires special access.

The fundamental idea behind OSINT is as follows:

Public information exists → Data is gathered → Information is analyzed 

## **OSINT Tools and Techniques** 

There are a ton of OSINT tools out there, both paid and unpaid. The most widely used OSINT tools will be the subject of discussion. The most crucial thing to understand is that the OSINT process entails using information pieces to be processed using a certain technology to learn more about a person or entity.

**1) Google Dorking:** Googling the queries or using Google Search. The main purpose of this is to search for text on web server pages that are open to the public. The search operators are the first tool for a search, and more advanced operators can be found here: [Search Operators](http://www.googleguide.com/advanced_operators_reference.html) 

Google Dorking, also known as “hacking” Google, is the process of using complicated search terms to get the results you want. For more information check out:  [Google Hacking Database](https://www.exploit-db.com/google-hacking-database) 

**Common operators are:** 

> * **inurl:**  Finds a URL that matches one of the keywords. 

> * **intitle:** Searches for all or any keyword occurrences in the title.

> * **filetype:** Looks for a certain filetype that is indicated in the query.
 
> * **ext:** used to distinguish between files with particular extensions, like.log. 

> * **cache:** reveals the web page version that Google has stored in its cache. 

**Example:**

![image](https://github.com/Redfox-Secuirty/Introduction-to-OSINT/assets/173128884/616630e9-375f-4842-b26e-a7c89bf429d7)

**Some other Search Engines:**

> * https://duckduckgo.com/

> * https://www.bing.com/

> * https://yandex.com/

2) [have I been pwned?](https://haveibeenpwned.com/)  This is a website where Internet users can check to see if their personal information has been exposed due to a data breach. Users can look for their own information by entering their username or email address, and the site collects and analyzes hundreds of database dumps and pastes that contain information from billions of compromised accounts. Users have the option to sign up for email alerts if their email address turns up in upcoming dumps. People have said that a website is a useful tool for Internet users who want to protect their own security and privacy.

**Example:** We are taking an example of an email address which was compromised in a data breach.

![image](https://github.com/Redfox-Secuirty/Introduction-to-OSINT/assets/173128884/f0cd0b79-5eef-4451-a5c0-9a7d2a095a65)

Here we can see that the account credentials were leaked in the Dubsmash Data breach. 

**3) [PimEyes](https://pimeyes.com/en):** PimEyes is a reverse image search engine for photos using cutting-edge techniques like facial recognition and artificial intelligence. Users can easily begin their search by uploading a picture of the person’s face. When an image is posted to the PimEyes website, it takes the tool less than a second to search the internet for similar pictures of the subject. It’s important to note that PimEyes does not consider social networking sites when performing its search. Instead, the app looks for photos that can be seen by anyone on websites, blogs, and other open platforms. 

For example, you can download an image of an unknown person from the Internet and upload it on the website.

![image](https://github.com/Redfox-Secuirty/Introduction-to-OSINT/assets/173128884/1e322b6b-60c0-4360-9564-18e1d71e1047)

Click or tap to view the details of the result. Now, access the website on which the photo appears:

![image](https://github.com/Redfox-Secuirty/Introduction-to-OSINT/assets/173128884/06714030-8f8f-49fe-a640-45c9fdef0c43)

The next step is to click to open the source website. This redirects to the website from where the image was uploaded.

**4) [Shodan](https://www.shodan.io/):** Shodan is a popular OSINT tool that can be used to find exposed assets. With the help of Shodan, one can find out the geographical locations where vulnerable devices are located throughout the world. When it comes to devices, Shodan has a huge footprint because the tool can be used to view live camera feeds.

We could search for a default password as an example.

![image](https://github.com/Redfox-Secuirty/Introduction-to-OSINT/assets/173128884/48a5d367-111f-4294-8ad6-85c5bf80bb43)

We have over 31,000 results in the default password and we can try to log in with the default password as shown below:

![image](https://github.com/Redfox-Secuirty/Introduction-to-OSINT/assets/173128884/4d5085b9-65f4-4882-85b4-7c15783bacac)

As a result, we got access to a router and other sensitive information.

![image](https://github.com/Redfox-Secuirty/Introduction-to-OSINT/assets/173128884/1fcf8b15-c877-4d5d-b4ca-aef8e4c8a7f9)

5) [Exif Viewer](http://exif-viewer.com/): “Exchangeable Image File Format” is what EXIF stands for. EXIF metadata is extra data that is kept in an image file. Important information like exposure, date and time, aperture, etc. is kept as part of the image file when a photo is captured on a digital camera. Even the GPS coordinates may be kept on devices that have location services enabled. Looking at this information may help you understand how the shot was taken.

![image](https://github.com/Redfox-Secuirty/Introduction-to-OSINT/assets/173128884/835d58a7-0c67-4d4c-ab9b-8898fd4e83bc)

Upload an image from the folder. We have taken a sample image from the Internet.

![image](https://github.com/Redfox-Secuirty/Introduction-to-OSINT/assets/173128884/5068e6ee-fab2-4478-b205-8eba4158bb46)

To view the meta data information of the image, click on the “Show Exif” button.

![image](https://github.com/Redfox-Secuirty/Introduction-to-OSINT/assets/173128884/3f8a0576-8791-4808-b055-eb47f3f96fce)

In this blog, we discussed some basic OSINT tools. We will be discussing OSINT Frameworks in the upcoming blog posts. 

By partnering with Redfox Security, you’ll get the best security and technical skills required to execute an effective and thorough penetration test. Our offensive security experts have years of experience assisting organizations in protecting their digital assets through [penetration testing services](https://redfoxsec.com/services/). To schedule a call with one of our technical specialists, call 1-800-917-0850 now.

Redfox Security is a diverse network of expert security consultants with a global mindset and a collaborative culture. With a combination of data-driven, research-based, and manual testing methodologies, we proudly deliver robust security solutions.

References: https://flashpoint.io/blog/what-is-osint-open-source-intelligence

“Join us on our journey of growth and development by signing up for our comprehensive [courses](https://training.redfoxsec.com/), if you want to excel in the field of cybersecurity.”