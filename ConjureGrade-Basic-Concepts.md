## Primary Objects

ConjureGrade breaks school grades into three building blocks.

1. Scores
    * Scores are the tiny ground up pebbles upon which all grades depend--it is simply any assignment that has a points possible and a points earned
1. Evaluations
    * Evaluations are collections of Scores--think of how a teacher breaks up assignments into Quizzes, Tests, Homework, etc. Each of those becomes it's own Evaluation in ConjureGrade, and has a collection of Scores
    * Evaluations can be Weighted ("Tests are worth 30% of your grade, while Participation is worth 5%") or NonWeighted ("There are three tests for a total of 300 points, a final worth 200 points, and 10 labs worth 25 points each")
1. Courses
    * Courses are essentially collections of Evaluations that are combined to get to overall grade
    * Courses can also be Weighted or NonWeighted, based on the type of Evaluations they contain

## Basic Flow

### Evaluations are defined first. 

Key information such as
* Number of Scores
* Point value per score
* Does the lowest (or two lowest or three or...) Score get dropped?
* Weight value of the Evaluation

is all defined.

Based on the Evaluation Points Per Score and number of Scores, 

### Scores are then defined.
* Points Possible
* Points Earned

Scores then have their grades calculated, and can be added to an Evaluation to get the Eval's grade.

### Courses Are Then Assembled.

Courses are defined by their Evaluations and has two class types to reflect the difference
* A Weighted Course has Evaluations where in each Evaluation, the Points Per Score is the same as in all other Evaluations--but each evaluation has a different weight value (.1, .25, etc). All the Weight Values added together total 1
* A simple Course has Evaluations where each Evaluation has a unique Points Per Score amount that reflects the value of that Evaluation's Scores

Once a Course has all the graded Evaluations, the grade for the Course itself can be calculated.

## Grade Scope

ConjureGrade has two grade scopes, or snapshot types--Overall and ToDate.

* The **Grade Overall** looks at all possible points--if there are will be a total of three 100-point Scores in the "Tests" Evaluation but only one Score is currently recorded, Overall Grade will be X/300 (where X is the points earned on the first Test)
* The **Grade ToDate** looks only at points currently possible--using the same example above, the ToDate Grade will be calculated on X/100 (where X is the points earned on the first Test). The other two are Schroedinger's Scores--they both exist but don't exist until there's a Score object with Points Earned.