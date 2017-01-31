Please follow the following Steps to Create Website for you College.

### Step 1: File Issue 
We at MozillaTN community following learning every contributor contribution in his / her college and outside of it. College is very important place where knowledge transfer is very high. Sharing knowledge between contributors of different college is important so we are hosting all the club website under [MozillaTN](mozillatn.github.io) , so it looks recognized well. 

File your issue, you have to answer basic questions **https://github.com/MozillaTN/clubs/issues**

### Step 2: Repo Creation
One of the contributor will create Repo, so you can create website there. The repository will be created based on answer for the following question
> **What name should your repo be**

Eg: https://github.com/MozillaTN/SRMKzilla

### Step 3: Create Gravatar Account for Maintainer.
College website maintainer/ designer plays very important role and will be the first point of contact whenever event happens in the college. So identifying them is very important. We request contributor to create  Globally Recognized Avatar. Follow steps given below to get your DP.

1. Create Account in [Wordpress](https://wordpress.com/) if not created.
2. Visit [Gravatar](https://en.gravatar.com/) Website
3. Click Sign in button in Gravatar, if you are logged in wordpress it will get automatically logged in.
4. Once you Sign-in first time it will goto https://en.gravatar.com/emails/  , You can see [Add a new image](https://en.gravatar.com/gravatars/new) button, click on it to have new Image.
5. After you upload your image, we need MD5sum to get image. So visit [HashGenerator Website](http://www.md5hashgenerator.com/)
6. There will be a big text Area under **Use this generator to create an MD5 hash of a string:**
7. In that text area, you have to enter you Email ID and solve captcha then click **Generate button** 
8. You will get a value like this **Your Hash: 41c39033134359ca0171676f23f5171d298**
9. Now you can have your image by generating the URL  https://www.gravatar.com/avatar/41c39033134359ca0171676f23f5171d298?s=256

>  In the URL https://www.gravatar.com/avatar/ is static

>  The Hash you got has to be appended after this **https://www.gravatar.com/avatar/** so it will become https://www.gravatar.com/avatar/41c39033134359ca0171676f23f5171d298

> Then you can have the size of image in pixel by adding ?s=256 , 256 means 256px , we can have upto 2048.


### Step 4: Clone the Repo
This is some what is small hack, but it is easier to do.

1. Clone our Theme repo using 
> **git clone https://github.com/MozillaTN/clubs.git**

2. Clone your College repo folder, now I am showing demo of SRMKzilla
> **git clone https://github.com/MozillaTN/SRMKzilla.git**

3. Then inside your college Repo folder you will see README.md file. Now create a folder named **docs**.
4. After creating the **docs** folder, you copy all the contents of from **clubs/docs** and copy in **your_college_repo/docs**

### Step 5: Changing Values for your club
Now inside **your_college_repo/docs** you will see a file named **_config.yml**. We will be changing few things in this file.
Change the following based on your college club.

1. Change the title so it will be reflected in website **title**: MozillaTN Club Name
2. Change the **description**
3. In **url: https://mozillatn.github.io/clubs** you have to change the **clubs** to **your_college_repo** so it will be like **url: https://mozillatn.github.io/your_college_repo**

Now save the file

### Step 6: Push it to github
After you save your file Please push is to github. As of now maintainer for every repo is limited.
Now you will be in **/your_college_repo/docs** folder, for first time commit we have to add all files. So use following command.

1. Add all the files in Repo
> git add *

When we type **``git add *``** it means we are telling git to add all the files in that repo.

2. Commit The added files
Next step is to commit with message what we have added or why we have added.
> git commit -m "Your Message"

When we type **``git commit -m "Your Message"``** it means we are telling the message why we added.

3. Push it to github
> git push origin master

We are saying to push the codes to **master** branch. You will be asked for username and password of github please provide them to push