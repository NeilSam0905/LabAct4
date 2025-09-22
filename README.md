INNER JOIN - shows rows with matching IDs
LEFT JOIN - shows all the rows on the LEFT table
RIGHT JOIN - shows all the rows on the RIGHT table
FULL OUTER JOIN - shows all the rows for both LEFT and RIGHT table
CROSS JOIN - shows every possible combination of rows
SELF JOIN - joins with itself so it only shows rows from itself

users-with-roles: Shows all users along with their assigned roles, showing only those with matching IDs in both tables.
users-with-profiles: Retrieves all users with their profile details, including users who have no profile.
roles-right-join: Retrieves all roles and the users assigned to them, including roles that have no users.
profiles-full-outer: Retrieves all users and all profiles, including those without a matching record in the other table.
user-role-combos: Shows every possible combination of users and roles.
referrals: Shows all referral relationships, showing who referred whom along with their emails.
latest-login: Shows each user’s latest login timestamp and IP address, including users who have never logged in.
