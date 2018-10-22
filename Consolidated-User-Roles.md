### Consolidated User Roles

Show the consolidated user roles (see Figure 2). Discuss the results of Figure 2, focusing on why some roles were merged, removed, and/or added.

![](https://lh3.googleusercontent.com/NAra3EGbXY6B5fYK3S6P-Xkm1VCCQviNJyY6Jl2_kqrhslQ93A0oC7OPjb6kWtZl7pHeGCT-QhTaFYxC07tmK3uiAIhzVkcfEqfg7SoXumuyXyfVwepOXFR_QZrJTT5QjXwdT__K)

Figure-2 is the consolidated list where we removed some of the roles. 

“Configuration Management Lead” and “Configuration Management Analyst” both seems to have similar access to the information and should perform similar operation in the new system. “Configuration Management Analyst” will be updating or inserting information more frequently than “Configuration Management Lead”. So, we kept “Configuration Management Analyst” role and removed the other one.

 Also, deployment of fixes can be done by “Team Lead”, “Application Owner” or “Technical Systems Analyst”. So, they all will have similar permission to update deployment related information. But “Technical Systems Analyst” will be the most frequent user. So we kept “Technical Systems Analyst” in the consolidated list and removed others.

Users like “Project Manager”, “Business Analyst” will be interested to see all the information stored in the system but they will not be responsible to update any of the information. So created “User with View permission” role and removed “Project Manager”, “Business Analyst”.
