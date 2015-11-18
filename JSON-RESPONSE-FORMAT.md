# Users

## users#create
* parameters
    * ``` javascript
			{}
	  ```
* response
    * ``` javascript
		{
			status : 'success'
		}
	  ```

## users/#destroy
* parameters
    * ``` javascript
			{}
	  ```
* response
    * ``` javascript
		{
			status : 'success'
		}
	  ```

## user/:alias_id#index
* parameters
    * ``` javascript
			{}
	  ```
* response
    * ``` javascript
			{}
	  ```

## user/:alias_name#index
* parameters
    * ``` javascript
			{}
      ```
* response
    * ``` javascript
			{}
	  ```

# Aliases

## alias#create
* parameters
    * ``` javascript
			{}
	  ```
* response
    * ``` javascript
		{
			status : 'success'
		}
	  ```

## alias#index
* parameters
    * ``` javascript
			{}
	  ```
* response
    * ``` javascript
		{
		  status: 'success',
		  aliases: [{
		    alias_id : int,
		    alias: 'alias1'
		  },...]
		}
	  ```

## alias/:id/#destroy
* parameters
    * ``` javascript
			{}
	  ```
* response
    * ``` javascript
			{}
	  ```

# Sessions

## sessions#create
* parameters
    * ``` javascript
			{}
	  ```
* response
    * ``` javascript
			{}
	  ```

## sessions#destroy
* parameters
    * ``` javascript
			{}
	  ```
* response
    * ``` javascript
			{}
	  ```

# Microposts

## microposts#create
* parameters
    * ``` javascript
			{}
	  ```
* response
    * ``` javascript
			{}
	  ```

## microposts/:id#show
* parameters
    * ``` javascript
			{}
	  ```
* response
    * ``` javascript
			{}
	  ```

## microposts#index
* parameters
    * ``` javascript
			{}
	  ```
* response
    * ``` javascript
			{}
	  ```

## microposts/:id#comment
* parameters
    * ``` javascript
			{}
	  ```
* response
    * ``` javascript
			{}
	  ```

## microposts/:id/hashtags/#create
* parameters
    * ``` javascript
			{}
	  ```
* response
    * ``` javascript
			{}
	  ```

## microposts/:id/hashtags/#index
* parameters
    * ``` javascript
			{}
	  ```
* response
    * ``` javascript
			{}
	  ```

# Flags

## flags/:micropost_id#update
* parameters
    * ``` javascript
			{}
	  ```
* response
    * ``` javascript
			{}
	  ```

## flags#index
* parameters
    * ``` javascript
			{}
	  ```
* response
    * ``` javascript
			{}
	  ```

# Messages

## messages/:user_id#create
* parameters
    * ``` javascript
			{}
	  ```
* response
    * ``` javascript
			{}
	  ```

## messages#index
* parameters
    * ``` javascript
			{}
	  ```
* response
    * ``` javascript
			{}
	  ```

# Subscriptions

## subscriptions/user/:alias_id#create
* parameters
    * ``` javascript
			{}
	  ```
* response
    * ``` javascript
			{}
	  ```

## subscriptions/user/:alias_name#create
* parameters
    * ``` javascript
			{}
	  ```
* response
    * ``` javascript
			{}
	  ```

## subscriptions/:hashtag#destroy
* parameters
    * ``` javascript
			{}
	  ```
* response
    * ``` javascript
			{}
	  ```

## subscriptions/user/:alias_id#destroy
* parameters
    * ``` javascript
			{}
	  ```
* response
    * ``` javascript
			{}
	  ```

## subscriptions/user/:alias_name#destroy
* parameters
    * ``` javascript
			{}
	  ```
* response
    * ``` javascript
			{}
	  ```

## subscriptions/:hashtag#destroy
* parameters
    * ``` javascript
			{}
	  ```
* response
    * ``` javascript
			{}
	  ```

# Miscellaneous

## search
* parameters
    * ``` javascript
			{}
	  ```
* response
    * ``` javascript
			{}
	  ```

## feed
* parameters
    * ``` javascript
			{}
	  ```
* response
    * ``` javascript
			{}
	  ```
