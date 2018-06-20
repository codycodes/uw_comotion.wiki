# Summer 2018 MakerSpace IT Deliverables

## Big ideas

1. Safety Training
2. Front desk swipe
3. Equipment
* Doesn't need to be dependent on safety training now
* Lock the computer
  * Require the user to be logging in to use the equipment
4. Metrics
* Get lasercutter job stats
* Provided UW stats


### Constraints

We have in total about 30 hours per week (20 hrs for cody and chuan + 10 hours for grant ramon and aaron) for two months, which is `30 * 8 = 240 hours`. Realistically **let's assume we have `100` hours to work with** (anything else is bonus). We also must work to create a small scope with limited budget resources available.


### Proposed Deliverables

#### Check if user passed safety quiz on MakerSpace entry

Safety is paramount for students who use the CoMotion MakerSpace at the University of Washington. Being able to verify that a student took safety training will ensure they meet a minimum requirement of understanding MakerSpace safety before being able to use the space.

The process is as follows:

##### General overview

1. User is able to swipe their card or potentially their netID to a computer
2. computer then queries a UW Group for membership in the `passed_safety_quiz` , and `sign_user_agreement` group
3. If the user is in both groups, he/she is able to use MakerSpace. Some signal lets front desk know they are allowed in.
4. If they aren't then they cannot use the MakerSpace until they are in the group. Some signal lets front desk know they are unable to come in at this time.
5. The computer will show the reason why they are not allowed, with certain nice UI design to encourage to do so.

##### Technical overview

Client side:
  On the front desk computer:
    1. Get the User card ID -> Server -> Result (`pass` or `need to sign agreement` or `Fail` (Didn't pass the quiz))
  On Google Sheet (Agreement and Quiz)
    Integrate with the Server. 
    New Input -> Server -> Add new member into the group

Server Side functions which needed to be implemented:
  1. input `cardid`, (get the card `regID` back and then call API), get `netid` back  (PWS API) **Private Function**
  2. Input `netid` and check whether in the group  ( `passed_safety_quiz` or `took_safety_quiz`) (Group API) **Allow private key access**
  3. give a `netid` and group name, to add the member into that group  (Groups API) **Allow private key access**

## Milestones

These are the list of milestones we hope to accomplish over the span of the two or so months we'll have to develop and deploy these changes at the MakerSpace.

- [ ] Documentation
- [ ] API
- [ ] Web Server


1. Have Chue help or get permission make an Azure account
2. Create an Azure VM
3. Apply for a UW certification
4. Create a static IP for the VM
5. Register VM with domain makerspace.comotion.uw.edu
6. Test deployment of code!


### Documentation

####  Questions

- [ ] How do we add users to groups (programmatically/manually)?
       Mkspace0 account would have the access to creat sub_groups and makerspace staff would have the access to add members manually. 
  * TODO: Document this process
- [ ] Do we want to redirect users who aren't in the `took safety quiz` group to a link where they can take the quiz?
      Show the info about the when is the Safety Training sessions. 
- [ ] How can we track how much users are actually using the equipment when their request hits our server?


#### Annual Cost for 2018 - 2019

* API - free
* Certificate to connect to UW - free
* Certificate to connect to server - \*free (depends on using EFF Certbot or buying one)
* domain - free
- [x] web server
  * Azure
    * Two options which can be viewed at http://bit.ly/2JJeboF:
      1. option 1 is the first one and has 32GB HDD
      2. option 2 is the second one and has 128GB SSD (lowest storage option for SSD)

### API

- [ ] Request subdomain to associate with Azure server IP
  * http://bit.ly/2JHIpJ0
- [ ] Decide if we need InCommon or UWCA certificate
  - [ ] Request a certificate (see below info)
    * http://bit.ly/2Jvvf5H
    * Certificate Service allows University of Washington DNS domain contacts to request and manage certificates for their web servers and applications.
      * **InCommon certificates are most efficacious for web servers.**
        * if the certificate is for website SSL
          * InCommon certificates have a maximum lifetime of two years starting 2018-03-01
          - [ ] [obtain a cert](http://bit.ly/2y4ld6d)
      * **UWCA certificates are necessary for some server-to-server applications.**
        *  for authenticating to a UW web service (e.g. student web service or person web service
- [ ] certificate testing
    * using existing infrastructure (e.g. Ramon's code)
    * cloud server

### Web server
- [ ] [Constraints UW says we should look at]( http://bit.ly/2y65cfZ)
  * number of website visitors
    * Varies but probably no less than 10 and no more than 1,000 requests per day (for now)
  * type of visitors (UW vs non-UW)
    * Both
  * technical knowledge of visitors
    * Prospective or current MakerSpace users mainly comprising of UW students
  * platform used by visitors (Windows vs. Macintosh)
    * This will be web-based and platform-agnostic
  * ability to pre-install root cert beforehand
  * volume of SSL connections
  * cost of supporting visitors
  * cost of purchasing a certificate
    * We can use EFF's certbot to install a free HTTPS certificate. See [certbot](http://bit.ly/2y8xtTg)
- [ ] Decide on a page structure to use (e.g. makerspace.comotion.uw.edu/check_in)
- [ ] Develop an interface which students can use to verify their `passed_safety_quiz` status
  - [ ] Add authentication to access the portal (login)
    * Check out user experience

## Upcoming TODO:
- [x] Plot milestones for API access
- [ ] User experience for logging into the login station
  * What happens when you aren't in `passed_safety_quiz` group
    * QR code and a bitly link with quiz
      * Kiosk to take the quiz next to login station
- [ ] Create documentation requirements
  * Come up with questions
- [ ] Create timeline
- [ ] Come up with more ideas
- [ ] TODO: API cost estimation using Azure "lambda functions" instead and how?
- [ ] Research AWS solutions and cost

## Future Ideas:

* Getting metrics for how often students come into the makerspace
  1. we should track people's each visit,
  2. what he/she did, like the access to laser cutter machine? or using share space pc, or submit a 3d print log,
  3. what time they come in, when in a quarter.
  4. how long each time.
* Later I'd love to be able to create and automate the Google Sheets to UW Groups process
* Potentially asking students what they want to use when they're coming to the MakerSpace
* As well as automate the processing of the docusign by using their API
* Research API solutions for potentially creating our own API python wrapper for this purpose.
