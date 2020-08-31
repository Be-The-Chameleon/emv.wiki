Long lived tokens are generated through your developers.facbeook.com/apps app.  After you generate a long lived token, it is valid for 60 days and needs to either be refreshed before then, or it needs to be generated again through developers.facebook.com

Refresh URL: https://graph.instagram.com/refresh_access_token?grant_type=ig_refresh_token&&access_token={access-token} 

To refresh a token, take your current token and replace {access-token} in the above URL.  Then go to /Settings/Secrets in this git and update said token. Be sure to keep private record of your token so you can refresh it at a later date. 