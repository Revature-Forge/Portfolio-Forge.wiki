# Week 1 
## Wednesday

Munib - We went over Redux. we're going to practice a bit and make some small projects to get familiar with making Redux applications

Dylan - We were having internet problems. We're going to be studying today and preparing for our 1 on 1s

Javier - Yesterday me and Muhammad installed Lombok and ran the application and Created a user. It took me a bit to find out what the admin credentials were. Today I'll be testing out the application and figure out its workflow and figure out where on the back-end we are going to insert our code

Rose - Jack and I both watched some videos about Auth0. Our problem right now is that since it has its own way of authentication, it has its own way it outputs the data. So we need to integrate this. Tonight I'm going to try and get more comfortable. 

Bryan - We are refactoring, just trying to figure out what data to display to the admins

Aaron - We're still familiarizing ourselves with the code-base. 

## Thursday 

Muhammad - We almost have the email part done. We just have to check for a few more if-elses. We have to make a check of when it's reviewed, not when its submitted

Hong - We started watching some stuff on how to set up our Docker

Jack - we've been doing some research on Auth0. We are trying to figure out how to integrate this into the project. We are having trouble trying to figure out a solution for what to do if the google login is valid, but that user is not an employe

Munib - we got our redux working, just having some problem getting the backend to start running. 

Aaron - I just installed Lombok. I need to get this thing running and figure out where the Admin is getting the responses from

Hong - Setting up some Docker compose

Bryan - Our project didn't work on the backend. So we were trying to fix that so we can work on it further.

Dylan - We are still trying to come up with a game plan. We are planning on creating new model that the API can call to get a single portfolio out instead of each individual component having its own.

## Friday

Jack - I may need some help to set up the backend because I have been having trouble getting it to start

Munib - Our group is getting close to finishing so our group should be able to make a pull request later today

Bryan - We just got the backend and frontend working so now we can spend time working on our part.

Muhammed - Me and javier finished our part yesterday. We have been finizaling it getting appropriate headers and bodies for the email portion

Aaron - Yesterday I got it to send the reviewer's first and last name as well as submission and review calculation.

Dylan - We are trying to figure out how we want to consolidate the repos. We are basically trying to figure out the code and trying to make a game plan based on what we are seeing.

June - We have been making progress, though both of us have each had our share of blockers.

# Week 2

## Monday

June - Finished our component - just need to figure out a way to set the person who approved the portfolio

Javier - Over the weekend, since we had the email done, we did some testing. We found out that it works well for almost every email service except for outlook, which uses Word to display emails.

Jack - So I finished the Auth0. I customized the logout button to log out an Auth0 logout. I created a custom field registration.

Aaron - I wrote a function to calculate the response time, but there was an error with calculating the time in the frontend.

Ling - Me and Bryan we were working on the front page for the admin. 

Billy - We are still trying to figure out a plan of attack for reducing the number of calls.

Muhammad - I started looking at how to download the portfolio as a pdf and was looking for a partner. 

## Tuesday

June - We finished our main part of the project. We spent a lot of yesterday finishing up and helping out where help was needed

Dylan - We have sorted out where everything goes. 

Jack - Finished the Auth0 for now. There was a bug in the log out, but everyone can log in just fine. I suggest that the team working on Redux merge to help reduce conflicts later down the road.

Munib - We had some trouble with Redux since Admins and Users are stored in different places when they log in. But we got that pretty much sorted out

Aaron - Yesterday I finished the Average response time code and submitted a pull request. So I need to work on refactoring the code to make it fit. 

Javier - After I finished the email parts, we started working on sending an email with images. There was an error with the images being sent as attachments, but Muhammad got it sorted out.

## Wednesday

Hong - Yesterday I spent the day doing actual portfolios. Today I will be working on panels.

Munib - I was ready to do a pull request. But when I updated from origin main I noticed that I had a lot of merge conflicts so I need to sort those out before creating a pull request.

Nattee - Yesterday I uploaded code to the github. I added redux query, so that if it's loading, it says its loading with a spinning icon. If there's an error it will say

Aaron - I've been done with response time stuff, I spent some time refactoring service code and controller code. I posted the code so that the relevant team could handle the code

Dylan - Me and billy looked at the stuff, they're pulling the information and storing it in a lot of different places. So we plan on storing the portfolio in the Redux store so that there is one call to get it

Javier - We finished polishing up our code. Today we will be studying and working on ensuring the passwords for emails are secure.

Ling - I'm almost finished with the backend for the Reports page. We will finish up today doing the Reports page and combining the components

Jack - Finished and waiting for a review of the Auth0 and working on study guide for panels. 

## Thursday

Hong - reviewing for panel at 12:00, went over June's front end codes yesterday and found out she wrote the code for admin id.

Javier -  I've just been reviewing for panel at 12:00 I'll work in environment variables on the project and hopefully submit a PR by the EOD

Dylan - Billy is studying for panel tomorrow, i am working with Munib with adding a portfolio into the redux store. he is having some problems with the backend cause I'm pretty sure there is nothing set up to get the information yet and I'm not sure what he is even trying to pull yet. so looking into that

Aaron - After I fixed the field injection I pushed it to the portfolio-calls branch yesterday.  Today I am preparing for my panel which is tomorrow.

## Friday

June - Yesterday I had my panels and I did the application for Infosys. Today I will be helping out everyone who needs help.

Aaron - I will be spending the day Studying for panels

Munib - Redux team needs to connect with teams who need 

Javier - Yesterday was my panel. I've tried working more on it, but since I have an interview today it was back to studying.

Jack - Today is my last day working on this so I want to make sure I know how this code-review stuff works.

Bryan - I will be adding in June and Aaron's components today.

# Week 3
## Monday

Hong - Last Friday I studied a lot of Tim's videos, especially the Redux code. After that I looked at Mubib and Nattee's code and couldn't understand it. I wanted to review any code changes that occured over the weekend.

Aaron - Friday I submitted my response-time pull request. Then I refactored controller layer to service layer. 

Javier - Submitting my pull request. I've just been working on some small details. It should be done this today this time.

Dylan - Friday, Munib helped me get the full portfolio into the redux, it's just a matter of setting the value.

Munib - Today I'll be working with Dylan to see what else he needs.

Bryan - For the report page, I added the admin chart. I'll be working with June to add the average response time

## Tuesday

Aaron - I was helping Ling get the backend working with the front end

Hong - I was working on Unit Testing

June - I got unit testing to work in a cursory setting

Billy - We need help with reducing the number of calls

Bryan - The backend is working, the chart is working. I just need to get the data.

## Wednesday

Hong - Yesterday I refactored the JUnit entirely. So anyone who needs unit testing needs to tell me so I can add it.

Aaron - Yesterday I tried to help out with the admin reports page. I think we got it sorted out. I readded some code that was removed to ensure that my code works

Ling - Admin page is basically finished. We just need to meet with brian 

Billy - Yesterday I continued working on the axios call reduction, but I could not get it finished by end of day. It ended up being a much larger scoped project than initially anticipated.