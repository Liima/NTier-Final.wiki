## users#create
``` javascript
{ status : 'success'}
```
## users/alias#create
``` javascript
{ status : 'success'}
```
## users/alias#index
``` javascript
{ 
  status: 'success',
  aliases: [{
    alias_id : int,
    alias: 'alias1' 
  },...]
}
```
## users/#destroy
``` javascript
{ status : 'success'}
```
## alias/:id/#destroy

## sessions#create
## sessions#destroy
## microposts#create
## microposts/:id#show
## microposts#index
## user/:alias_id#index
## user/:alias_name#index
## microposts/:id#comment
## flags/:micropost_id#update
## flags#index
## messages/:user_id#create
## messages#index
## microposts/:id/hashtags/#create
## microposts/:id/hashtags/#index
## search
## alias/:alias_id/subscriptions#create
## alias/:alias_name/subscriptions#create
## subscriptions/:hashtag#create
## alias/:alias_id/subscriptions#destroy
## alias/:alias_name/subscriptions#destroy
## subscriptions/:hashtag#destroy
## feed