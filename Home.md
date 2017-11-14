# Welcome to the emailcodebase FAQ

## What is the email codebase?
The goal of the email codebase is to provide a resource of consistently updated, well-tested, functional, and flexible HTML and CSS for use in email marketing campaigns.

## In which email environments is it supported?
The email codebase functions well in the following environments:
* AppleMail 9-11
* Lotus Notes 8-8.5
* Outlook 2000-2016
* Windows 10 Mail
* Android 4.4-6.0 native app
* Google Inbox (Android 6.0)
* Gmail App (Anrdoid 6.0)
* Gmail App IMAP (Android 4.4)
* Gmail App (iOS 10.3)
* Inbox by Gmail (iOS 10.3)
* iPhone 5/S (iOS 6-7)
* iPhone 6/S/+ (iOS 8-9)
* iPhone 7/+ (iOS 11)
* iPhone 8/+ (iOS 11)
* iPhone X (iOS 11.0.3)
* AOL Mail (IE/FF/GC)
* Comcast (IE/FF/GC)
* G Suite (IE/FF/GC)
* Gmail (IE/FF/GC)
* Inbox by Gmail (GC/FF)
* Office 365 (IE/FF/GC)
* Outlook.com (IE/FF/GC)
* Yahoo (IE/FF/GC)

## What do you mean "functions well"?
It is impossible to create an email codebase which produces the exact same user experience in all environments; Lotus Notes 7 will never support responsive techniques. The goal then is to provide a consistently positive user experience in all email clients. 

Email environments are notoriously quirky. Often solving for one rendering challenge creates challenges in other rendering environments. Focusing on the major email clients by market share (http://www.emailclientmarketshare.com), the email codebase solves for 99% of use cases.

## What is this CSS naming convention?
Block Element Modifier (BEM) is a methodology that helps create reusable components and code sharing in front-end development (http://www.getbem.com).

## Why BEM?
One word: portability. Any email developer worth her/his salt has picked up another developer's project in the past and spent countless hours decoding CSS classes; it's the seventh circle of hell. BEM uses semantic naming to describe that which it modifies and how. Using this technique will allow a developer (maybe you if you revisit a project in 6 months) to quickly understand "padding__horizontal--5pc" means this element will have it's horizontal padding updated to 5% once media queries engage. That's surely easier and faster to process than "paddlr5pct."

## How often will the codebase be updated?
As often as possible. That said, full time developers lack time to support open source projects. The commitment, therefore, is at least quarterly. As new, major developments arise from Google, Microsoft, et al., more timely updates will follow.

## What's the difference between the files?
`00_Responsive_Shell` is the stripped-out version of `01_Responsive_Example`. 

`02_Hybrid_Shell` is the stripped-out version of `03_Hybrid_Example`. 

If new to the email codebase, start with the Examples to understand the code architecture. When ready to develop, grab one of the Shells and have at it.

## What's the difference between Responsive and Hybrid?
Responsive is dependent on media query support to "respond" to different device/window sizes. Rendering environments which support media queries constitute roughly 90% of the market. Distinctly, Responsive supports content swapping (show/hide functionality) between desktop and mobile environments.

Hybrid is not dependent on media query support to respond to different device/window sizes. Hybrid performs well in 95% of rendering environments but does not support content swapping. As such, Hybrid excels when paired with a content designer who understands Hybrid architecture.

## Who do I contact if I see something wrong or have a suggestion?
Please email emlcodebase@gmail.com.

## Why is the email emlcodebase@gmail.com instead of the full emailcodebase@gmail.com?
Some other developer jerk took emailcodebase but didn't claim the github username. ¯\\__(ツ)__/¯