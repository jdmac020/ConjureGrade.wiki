Page in PROGRESS.

You can see some examples over [here](https://github.com/jdmac020/GradeTrackerApp/blob/master/GradeTrackerApp/GradeTrackerApp.Domain/Courses/Service/CourseService.cs) (Excerpt Below): 

    private void CalculateGrade(CourseEntity course)
        {
            var courseWizard = new CourseWizard();
            var evalSpells = new List<EvaluationResult>();

            var evals = EvaluationService.GetEvaluationsForCourse(course.Id);

            foreach (var eval in evals)
            {
                var castedEval = (EvaluationDomainModel) eval;
                var weighted = castedEval.Weight != 1;

                evalSpells.Add(new EvaluationResult
                {
                    Weighted = weighted,
                    WeightAmount = castedEval.Weight,
                    PointsEarned = castedEval.PointsEarned,
                    GradeToDateRaw = castedEval.CurrentPointsGrade,
                    GradeOverallRaw = castedEval.FinalPointsGrade,
                    PointsPossibleOverall = castedEval.TotalPointsPossible,
                    PointsPossibleToDate = castedEval.CurrentPointsPossible
                });
            }

            ICourseResult courseSpell = null;

            if (evalSpells.Any(es => es.Weighted))
            {

                //foreach (var eval in evalSpells)
                //{
                //    eval.GradeOverallRaw =
                //        MathApprentice.CalculateRawPercentage(eval.PointsEarned, eval.PointsPossibleOverall);
                //    eval.GradeToDateRaw =
                //        MathApprentice.CalculateRawPercentage(eval.PointsEarned, eval.PointsPossibleToDate);
                //}

                courseSpell = new WeightedCourseResult
                {
                    Evaluations = evalSpells,
                    
                };

                courseWizard.Course = courseSpell;

                courseWizard.UpdateAllGrades();

                var courseResult = (WeightedCourseResult)courseWizard.Course;

                course.CurrentPointsGrade = courseResult.GradeToDateRaw;
                course.FinalPointsGrade = courseResult.GradeOverallRaw;

            }
            else
            {
                courseSpell = new CourseResult
                {
                    Evaluations = evalSpells
                };

                courseWizard.Course = courseSpell;

                courseWizard.UpdateAllGrades();

                var courseResult = (CourseResult)courseWizard.Course;

                course.PointsEarned = courseResult.PointsEarned;
                course.TotalPointsPossible = courseResult.PointsPossibleOverall;
                course.CurrentPointsPossible = courseResult.PointsPossibleToDate;
                course.CurrentPointsGrade = courseResult.GradeToDateRaw;
                course.FinalPointsGrade = courseResult.GradeOverallRaw;
            }

            
}