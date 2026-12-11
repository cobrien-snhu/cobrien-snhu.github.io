---
layout: page
<!-- title: Caitlyn OBrien -->
<!-- feature_image: "20260806_203104.jpg" -->
---

<section class="hero">
   <span class="hero-eyebrow">Hello, I'm Caity</span>
   <h1>Software Developer &amp;<br>
      <span>Creative Problem Solver.</span>
   </h1>

   <p>Building thoughtful, user-centered solutions with intuitive design and efficient architecture.</p>

   <div class="hero-actions">
      <a href="#projects" class="btn-primary">Explore My Work</a>
      <a href="https://github.com/cobrien-snhu" class="btn-secondary">Github</a>
   </div>
</section>
   
## About<br/>
I need to fill this in but will probably do it at the last minute like I usually do!

## Projects<br/>
*  [Shelfy](#shelfy)<br/>
    * [About Shelfy](#about-shelfy)<br/>
    * [Shelfy: The Original](#shelfy-the-original)<br/>
    * [Code Review](#shelfy-code-review-video)<br/>
    * [Enhancement One](#enhancement-one)<br/>
    * [Enhancement Two](#enhancement-two)<br/>
    * [Enhancement Three](#enhancement-three)<br/>
    

## Shelfy
<br/>
### About Shelfy
<br/>
:sparkles: Shelfy is an inventory app I started in my CS 360 Mobile Architect and Programming class at SNHU. I was inspired to create it to help my mom with her soap-making business. It uses Google Firestore and Firebase for user and database management. The app is meant to be used by hobbyists or small businesses to easily keep track of their inventory or collection in a cozy interface meant to provide a sense of comfort to the user.<br/>
<br/>
Shelfy can be used online or offline, as a guest or a registered user, and has customizable attributes to fit multiple items and purposes.<br/>
<br/>
To perform offline, Shelfy uses a Room/SQLite local database, local-first reads and writes, and an incremental sync with Firestore. With this, Shelfy can also sync across multiple devices.

### Shelfy: The Original
<br/><br/>

### Shelfy Code Review Video
<br/>
<a href="https://youtu.be/FE8pGj7zcKc" target="_blank">2026 Capstone Project Code Review</a>
<br/><br/>
### Enhancement One
<br/><br/>
Planned work:
MVVM across every screen, a single Firebase gateway, repositories, auth through the data layer, sign-out with data cleanup, and custom attributes with validation (pushed to Enhancement Two).<br/><br/>

Unplanned work:<br/>
<br/>
### Enhancement Two
<br/><br/>
Planned work:<br/>
Radix trie search (O(k + r) instead of O(n·m)), ListAdapter with DiffUtil, filtering moved into the ViewModel with MediatorLiveData, unit tests for the trie, and completed the custom attributes from Enhancement One.<br/><br/>

Unplanned work:<br/>
New theme, more modern UI
<br/>
### Enhancement Three<br/><br/>

Planned work:<br/>
A Room/SQLite local database, local-first writes, offline support, paged incremental sync, a composite index, soft deletes, and expanded Firestore rules (get/list split, an enforced page limit, field validation).<br/><br/>

Unplanned work:<br/>
Fixed QR Scanner permissions and added shortcut to settings if denied. 
