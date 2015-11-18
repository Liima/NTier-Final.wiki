# Users
## users#create
``` javascript
{ status : 'success'}
```
## users/#destroy
``` javascript
{ status : 'success'}
```
## user/:alias_id#index
## user/:alias_name#index

# Aliases
## alias#create
``` javascript
{ status : 'success'}
```
## alias#index
``` javascript
{ 
  status: 'success',
  aliases: [{
    alias_id : int,
    alias: 'alias1' 
  },...]
}
```
## alias/:id/#destroy

# Sessions
## sessions#create
## sessions#destroy

# Microposts
## microposts#create
## microposts/:id#show
## microposts#index
## microposts/:id#comment
## microposts/:id/hashtags/#create
## microposts/:id/hashtags/#index

# Flags
## flags/:micropost_id#update
## flags#index

# Messages
## messages/:user_id#create
## messages#index

# Subscriptions
## subscriptions/user/:alias_id#create
## subscriptions/user/:alias_name#create
## subscriptions/:hashtag##destroy
## subscriptions/user/:alias_id#destroy
## subscriptions/user/:alias_name#destroy
## subscriptions/:hashtag#destroy

# Miscellaneous
## search
## feed