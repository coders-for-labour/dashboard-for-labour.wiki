## Overview
Topic Editors are at the heart of Dashboard for Labour (D4L). We want to create a people powered tool and that means opening things up to as many people as we can. You're here most likely because you've been asked to contribute to the project as an Editor.

We need Topic Editors to follow news around their Topic in real-time paying particular attention to lies and hostile news and providing quick summaries, background, insights and resources from around the internet. 

The goal is not to produce a static set of data so much as to follow stories in real-time and provide resources linked to what people are going to be talking about today and in the next few days.

The main point is to put these resources in end-users hands to take Labour's positive policies and stories out onto the wider-internet.

Being a topic editor is demanding.

### Core Features
- Realtime PWA
- Topics
- Issues
- Constituencies
- Thunderclap (Tweetstorm)

**Real-time**

The app is a real-time PWA (Progressive Web App) that is scale-able to 100,000s of simultaneous users. This means that changes made by Editors are propagated instantly to whoever has the app open. As a PWA the app can be installed quickly and easily with much less friction that native Apps.

**Topics**

Topics form a simple taxonomy with a parent/child relationship and no limit to the depth. Topics have a brief summary and list sub-Topics and Issues. Topics can be published and unpublished. Once unpublished the Topic may not be instantaneously re-published[1].

**Issues**

Issues are where content can be added into the system. Issues contain Events and Resources. Events are displayed in a timeline, in reverse chronological order. Each Event contains a Statement and Response, both of which can have any number of links to either articles/tweets, images or documents. D4L will expand links to display article summary information or image preview. Resources are not dissimilar to Event links, but allow Editors to upload their own images to D4L to be hosted for end-users.

**Constituencies**

Constituencies are just Topics that are created automatically when end-users search for Constituencies using the tool on the home page. They have all the features of a normal Topic but the intention is that they allow local CLP users to publish local topics as to aid with local canvassing efforts.

**Thunderclap**

Thunderclaps are quick and easy to create and can be linked to topics. The idea being that we can do them quickly and easily; there is minimal friction to getting users signed on.

### Access
The app is hosted on https://dashboard.forlabour.com.

**Authentication is done via Twitter. You need to provide your twitter handle so that you can be given admin access.**

There are three levels of access:
- Public (Read-only access)
- Editor (Admin rights to a single Topic and its sub-Topics)
- Super (Admin rights to everything)

### Ground Rules
- Accuracy matters; always show sources
- Less is more
- Fast is better than slow
- Plan your topic
- No personal attacks or swearing
- Be demanding; ask for features


[1] The reason for this is that the system does not distribute unpublished topics automatically to public users.