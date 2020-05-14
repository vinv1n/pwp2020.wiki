# Important information for final deadline


:bangbang:&nbsp;&nbsp;**This chapter should be completed by final deadline** *(see course information at [Lovelace](http://lovelace.oulu.fi))*

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Chapter summary</strong>
</summary>

<bloquote>
In this section we would like that you reflect about the work you have done during the course.
<h3>SECTION GOALS:</h3>
<ul>
	<li>Reflect about own learning</li>
	<li>Feedback on course instruction</li>
</ul>
In this section we are going to evaluate also the project management


</bloquote>

</details>

---

---
<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Chapter evaluation (max 4.5 points)</strong>
</summary>

<bloquote>
You can get a maximum of 4.5 points after completing the Analysis and Reflection section.
</bloquote>

</details>

---

# Analysis and reflection

## Future Work

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Explain how you would improve your RESTful API and your client application. Try to develop the ideas, and explain why each improvement is needed

</bloquote>

</details>

---

---
<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Evaluation criteria(max 1.5 points)</strong>
</summary>

<bloquote>
<ul>
	<li>Future work is provided and carefully thought out: <strong>1.5</strong></li>
</ul>
</bloquote>

</details>

---



Our RESTful API could be improved in numerous ways.
During the implementation of our API,
we have already found out
many issues and places for improvement
that we had not considered nor foreseen
in the design phase.
For example,
the devices and device groups
were originally a top-level resource,
but during implementation
we noticed that they always belong to a user,
so they should be below the user resource
in the resource and URI hierarchy.
That is actually now fixed, but
it probably could still be fine-tuned.

The most essential thing that should
be implemented for our API is the
user authentication.
If that would be implemented,
then the API would function as we have
designed it to, because then
the devices and device groups could be
properly linked to users and only be
accessed by their owners.
At the moment, the ownership concept
is not really functioning, because
everyone can see and edit every resource.

The client could be improved by
rewriting it with a better javascript framework.
Now it is only a minimal working example client.
If the authentication to the API would be
implemented and enforced, the client could
then use all the features by provided by the API,
namely exposing functionality to
access the devices and device groups.





## Lessons learnt

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Discuss in this section the things that you would have done differently if you started the project after this course ends.

</bloquote>

</details>

---

---
<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Evaluation criteria(max 1.0 points)</strong>
</summary>

<bloquote>
<ul>
	<li>A short reflective description of what was learned while working on the project <strong>1.0</strong></li>
</ul>
</bloquote>

</details>

---



The following are Risto's thoughts,
as I am not qualified to speak for the others' behalf.
If I were to start this project again,
I would like to have more meetings during
designing the API,
to be able to discuss and create the design
collaboratively.
When there are many brains together designing
the API, many of the issues we have faced
could probably be avoided.
Now we faced many of the issues
during the implementation phase.
However, it still might not be possible
to foresee all the problems,
even with a thorough design process.
We could also have had more meetings in general,
to keep the progress up, but unfortunately
I think that all of us
were quite busy with other things,
so I am not sure whether that would
even have been possible.
At least for me it would have been
very challenging to use any more time to this.

Atte: I also learned that although the importance of the design phase
can not be stressed out enough,
it is still likely that a lot of alterations to the
design will happen in the implementation phase.
A more well-refined design would have
sped up the implementation and testing process, too.
Also, now thinking back I would propably choose a different
hypermedia format. We chose to use collection+json,
but that I know better, I don't think it is ideal.
What I also learned, is that it might not be smart or realistic
to work full time while also having multiple
project courses at the university.
All in all, three persons can put up a quite nice project
even with limited resources.

Juho: I have to agree with Atte on the importance of design phase. Furthermore I think that the we should have put more thought into database design, which was left with quite small amount of consideration. 

## Comments about the project

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Comment where you encountered the main difficulties while doing your project work. Discuss about the easiest/most difficult parts of the project. Provide convincing statements.

</bloquote>

</details>

---

---
<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Evaluation criteria(max 1.0 points)</strong>
</summary>

<bloquote>
<ul>
	<li>A short reflective description of the easiest/most difficults parts of the projects <strong>1.0</strong></li>
</ul>
</bloquote>

</details>

---



Probably one of the hardest parts was designing the API properly.
The fact that we had to move the resources to better URIs,
because the original URIs were not very good
semantically,
supports this statement.
Apparently designing and implementing the tests for the API
was at least quite time-consuming too.
Implementing the API would have been easier,
if we had used more time and brain resources
to designing the API better.
The lack of API design showed in the middle of project as we hadn't
thought about utilizing hypermedia efficiently from the beginning.
The user, device and devicegroup concepts we had planned
didn't really fit into a hypermedia navigation scheme as they were.



## Comments about the course

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Make sincere comments about the course. How this course could be improved? What should be changed? What should not be changed?


</bloquote>

</details>

---

---
<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Evaluation criteria(max 1.0 points)</strong>
</summary>

<bloquote>
<ul>
	<li>Useful course feedback - what we should change, what we should keep: <strong>1.0</strong></li>
</ul>
</bloquote>

</details>

---

The following is Risto's opinion.
Overall, I think that the course was
quite well organised and
certainly introduced me well to hypermedia,
which is a topic that I did not know beforehand.
Especially the ability to complete the project
with the strategy of only one final deadline
was very great, because I was so busy that
I would not have been able to keep up with
the mid-course project deadlines.
Fortunately, the other members of my group
were in a similar situation too.
I think that the vast amount of terms that we
had to learn and understand to be able to
understand hypermedia and design the API
was quite confusing.
At least to me, all the profiles and schemas
and their companions were not very clear,
at least not when we had to design the API.
In some way, it could be useful to
emphasise those terms a bit more,
especially if we need to understand them
to be able to design the API properly.
The fact that specifically Mason was used
in this course as kind of the only true hypermedia
format was slightly uncomfortable to me,
because it is quite explicit as a format,
which feels like too bloated to me.
When I read about Collection+JSON,
I liked its clean format a lot,
although during the course I came to realise
that it is not perfect for every situation either.
Of course, I do understand that the explicitness
of Mason makes it quite easy to understand
and to show the features and purposes
of hypermedia.
As a sidenote, all the "bloquote" tags in the wiki pages
should probably be "blockquote" tags.
This bothered me every time I wrote anything
to the wiki pages.
The structure of the wiki pages is also not
that clear when viewed with a normal text editor,
because of the explicit HTML formatting.
Using pure Markdown would allow the pages to
look more clear.

Atte: Once again, great work with the lovelace exercises!
I guess the checker could give more feedback and hints for some of the assignments,
but I understand that it's a never ending task with endless number of different pitfalls.

Juho: Overall I think that the course was quite good look into web development. The project at least in my opinion gave good look what web development actually is. 


## Resources allocation
|**Task** | **Student**|**Estimated time**|
|:------: |:----------:|:----------------:|
| Writing analysis and reflection | Risto | 1 h | 
|Reflection|Juho|0.5h| 
|Reflection and review|Atte|1h| 
|||| 
|||| 
