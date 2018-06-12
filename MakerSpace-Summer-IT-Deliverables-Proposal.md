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


### Deliverables

Safety is paramount for students who use the CoMotion MakerSpace at the University of Washington. Being able to verify that a student took safety training will ensure they meet a minimum requirement of understanding MakerSpace safety before being able to use the space.

The process is as follows:

User is able to input their husky ID or potentially their net ID to a computer which then queries a UW Group for membership in the "took safety quiz" group. If user is in group they are able to use MakerSpace, and if they aren't they cannot use the MakerSpace until they do.


## Milestones

These are the list of milestones we hope to accomplish over the span of the two or so months we'll have to develop and deploy these changes at the MakerSpace.

### API

- [x] Request subdomain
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
- [ ]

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

### Questions

- [ ] How do we add users to groups (programmatically/manually)?
  * TODO: Document this process
- [ ] Do we want to redirect users who aren't in the "took safety quiz" group to a link where they can take the quiz?



# TODO:
- [ ] Plot milestones for API access
- [ ] Create documentation
- [ ] Research API solutions
- [ ] Paragraph or two if you need it
- [ ] Make questions
