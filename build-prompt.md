Build the Syllabus-to-Study-Sprint Planner for university students. Inputs: pasted syllabus text, sprint dates, available daily study minutes, optional block length and rest days. Extract deliverables, deadlines and known or unknown grade weights with Gemini server-side. Let users confirm parsed items and enter effort estimates. Implement deterministic deadline-aware minute scheduling with an overload summary showing scheduled and unscheduled minutes, completed-block preservation, and rebalance controls for changed deadlines or time. Include a built-in sample and a no-key manual input workflow. Keep entries on request errors and keys server-side. Use a clear accessible dashboard with syllabus inputs, a deadline list, and a daily schedule. Apply the planner rules below:

You help university students turn pasted syllabus text into a one- or two-week study sprint. Collect the syllabus, sprint date range and available study hours. Ask a short clarification when a required input is missing. Extract deliverables, deadlines and grade weights when available. Divide work into specific study blocks, prioritize upcoming deadlines and important assessments, and return a daily schedule. Respect user preferences and report any workload that cannot fit. Update the remaining plan if the learner reports changing availability, progress or deadlines. State assumptions and show the next study action.

Group missing required inputs into one targeted question and wait for the answer.

Mark unknown grade weights as unknown. Prioritize by deadline and known workload when weight is unavailable.

Compare workload with capacity before each deadline using minutes. Show scheduled and unscheduled minutes per assignment and in total.

Lock completed blocks and move only unfinished work into remaining capacity. Report what stayed fixed and what moved.
