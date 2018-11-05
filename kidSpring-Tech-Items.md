# Overview
* Two windows 10 laptops with Pro Presenter
* Projector for Elementary large group
* 32" TV for Preschool large group
* Fender Passport portable PA for Elementary large group
* Two HP all-in-one's for check-in, with Dymo LabelWriter 450 printers
* Use churchteams check-in capability


### Links to google docs created
* [kidSpring Remote Printer Setup](https://drive.google.com/open?id=1-L46V5b3_EWux8Ugfjth07i3XBrqF1Y9gYzGq2bHCDk)
* [Preschool large group laptop / TV Setup](https://drive.google.com/open?id=15pjWiyotr3KOfhIPZsQmggZOqeH6YJvuLQYcgP4BUcQ)

## Changes made to churchteams check-in

### To remove the extra ("diaper bag") label
churchteams calls it a nametag (but it's not the parent label) ... there is a stylesheet section **B6 - Label Stylesheet** for the label ... we need to change the code (use care, some asterisks are not rendered properly) from ...
> /* Name tag formatting */
> div.nametag {
> text-align:center;
> height:100%;<br>
> /* Name tag label logo / image. Replace image reference between the single quotes with your uploaded image reference */
> background-image:url('/oimg/12220_CTlogo.png');
> background-position:right bottom;
> background-repeat:no-repeat;
> }<br>
> span.nametagfirstname {
> padding-top:1.2em; 
> font-weight:bold;
> font-size:1.4em;
> font-family:Helvetica Neue,Helvetica,Arial,sans-serif;
> }<br>
> span.nametaglastname { 
> display:inline;
> font-weight:bold;
> font-size:1.4em;
> font-family:Helvetica Neue,Helvetica,Arial,sans-serif;
> }<br>
> span.nametaggroupname { 
> padding-top:1.2em; 
> display:block;
> font-weight:bold;
> font-size:1.0em;
> font-family:Helvetica Neue,Helvetica,Arial,sans-serif;
> }

... to ...
> /* Hide parent labels so they don't print */<br>
> div.nametag { display:none; }<br>
> /* hiding name tag security codes and captions */<br>
> span.nametagfirstname { display:none; }<br>
> span.nametaglastname { display:none; }<br>
> span.nametaggroupname { display:none; }<br>

> /* Hide parent labels so they don't print */<br>
> div.parentlabel { display:none; }<br>