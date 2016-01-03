# Contao FE-Extension

* $URL/ghlogin redirects the user to the github-oAuth-Login

# Contao BE-Extension

## Settings

* [Settings] -> [Label: GitHubLogin-AdminUsers] -> [INPUT:JSON:User-Suffix]  

>default: 1601.com


* [Settings] -> [Label: GitHubLogin-AdminUsers] -> [INPUT:JSON:Admin-Users]  

>default: https://raw.githubusercontent.com/ADoebeling/contao-GitHubLogin/1601-admins.json

**OR**

* [Settings] -> [Label: GitHubLogin-AdminUsers] -> [INPUT:Company]  

>default: 1601com

* [Settings] -> [Label: GitHubLogin-AdminUsers] -> [INPUT:Group]  

>default: Contao-Admins

## User-DB

| DB-Field | Value     | Desc     |
|----------|-----------|----------|
| username | GitHub-Account: Username
| name     | GitHub-Account: Name
| email    | GitHub-Account: email
| password | $randomCrap
| gitHubLogin_gitHubUserId | GitHub-Account: ID
| gitHubLogin_token | $token | ???





