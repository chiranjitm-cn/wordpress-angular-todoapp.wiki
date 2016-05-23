# Todo App
Here's a snippet of the code we used to register our custom end points:

## Register Endpoint

**This registers the endpoint itself:**
```
/**
 * Custom endpoint for todo post-type.
 *
 * This registeres a route to accept POST/GET requests from authenticated users.
 *
 * The permission_callback lets us restrict access to this callback
 * based on any arbitrary rules we choose to define.
 *
 * @since 1.0.0
 */
function cfwprapi_register_custom_route() {

    register_rest_field( 'todo',
        'is_done',
        array(
            'get_callback'    => 'cfwprapi_get_is_done',
            'update_callback' => 'cfwprapi_update_is_done',
            'schema'          => null,
        )
    );

    register_rest_route( 'wp/v2', '/' . 'posts/todos/', array(
        array(
            'methods'         => WP_REST_Server::READABLE,   // GET method
            'callback'        => 'cfwprapi_get_todos',
        ),
        array(
            'methods'         => WP_REST_Server::CREATABLE,  // POST Method
            'callback'        => 'cfwprapi_add_todos',
            'permission_callback' => 'cfwprapi_can_user_have_access',
        ),
    ) );

    register_rest_route( 'wp/v2', '/posts/todos/delete/(?P<id>\d+)', array(
            'methods' => 'DELETE',                           // DELETE Method
            'callback' => 'cfwprapi_delete_todos',
            'permission_callback' => 'cfwprapi_can_user_have_access',
        )
    );

    register_rest_route( 'wp/v2', '/posts/todos/update', array(
            'methods' => 'PUT',                              // PUT Method
            'callback' => 'cfwprapi_update_todos',
            'permission_callback' => 'cfwprapi_can_user_have_access',
        )
    );
}
add_action( 'rest_api_init', 'cfwprapi_register_custom_route');
```
------------------------------------

## Permission Callback

**This checks the user's permission before letting them use the REST endpoint:**
(we are using [Basic Auth Plugin](https://github.com/WP-API/Basic-Auth) to authenticate)
```
/**
 * Callback to verify authenticated user.
 *
 * @since  1.0.0
 *
 * @param  object $request REST request object.
 * @return bool            True if user can save todos, otherwise false.
 */
function cfwprapi_can_user_have_access( WP_REST_Request $request ) {
    return current_user_can( 'manage_options' );
}
```
-----------------------------------

## Callback

**This is what our endpoint actually does:**

_**GET:**_ Fetch all todo items from the wordpress databse.

_**INSERT:**_ Adds a todo item as a wordpress custom post type "todo" item. It also accepts a due date parameter along with it which is saved in meta.

_**DELETE:**_ Deletes selected todo from the wordpress setup database.

_**UPDATE:**_ This endpoint is used to implement the feature of marking a todo complete or incomplete.

_**GET Endpoint Callback:**_
```
/**
 * Callback to get all todo items.
 *
 * @since  1.0.0
 * @return WP_REST_Response
 */
function cfwprapi_get_todos( $data ) {

    $posts = get_posts( array(
        'post_type' => 'todo',
        'numberposts' => 10
    ) );

    // If array is empty, throw an error
    if ( empty( $posts ) ) {
        return new WP_REST_Response(
            array(
                'code'    => 'no_data_found',
                'message' => __( 'No todo data is found.', 'cfwprapi' ),
            ),
            500
        );
    }

    // Return post data when succeeded!
    return new WP_REST_Response(
        array(
            'code'    => 'fetched_all_todo_items',
            'message' => sprintf( __( 'Successfully fetch all todo items.', 'cfwprapi' ) ),
            'data'    => array(
                'response' => $posts,
            ),
        ),
        200
    );
}

```

_**INSERT Endpoint Callback:**_
```
/**
 * Callback to insert todo data.
 *
 * @since  1.0.0
 *
 * @param  object $request REST request object.
 * @return WP_REST_Response
 */
function cfwprapi_add_todos( WP_REST_Request $request ) {

    // Get the todo data out of the request
    $params = $request->get_params();
    $todos = $params['todos'];

    // If array is empty, throw an error
    if ( empty( $todos ) || ! is_array( $todos ) ) {
        return new WP_REST_Response(
            array(
                'code'    => 'todo_bad_data_error',
                'message' => __( 'Todo data is missing.', 'cfwprapi' ),
                'data'    => array(
                    'request' => $params,
                ),
            ),
            400
        );
    }

    // If todo function is missing, throw an error
    if ( ! function_exists( 'cfwprapi_add_todos_data')  ) {
        return new WP_REST_Response(
            array(
                'code'    => 'add_todo_method_missing',
                'message' => __( 'Adding todo data unavailable. Method may be not defined.', 'cfwprapi' ),
            ),
            501
        );
    }

    // Save our todo data
    $response = cfwprapi_add_todos_data( $todos );

    // If we got bad response, throw an error
    if ( ! $response ) {
        return new WP_REST_Response(
            array(
                'code'    => 'save_failed',
                'message' => __( 'Save failed, please try again.', 'cfwprapi' ),
                'data'    => array(
                    'response' => $response,
                    'request'  => $request,
                ),
            ),
            500
        );
    }

    // Return post-id when succeeded!
    return new WP_REST_Response(
        array(
            'code'    => 'successfully_saved',
            'message' => sprintf( __( 'Successfully inserted .', 'cfwprapi' )  ),
            'data'    => array(
                'response' => $response,
            ),
        ),
        200
    );
}


/**
 * Callback to actually insert todo data.
 *
 * @since  1.0.0
 *
 * @param  array $todos
 * @return array $post_ids
 */
function cfwprapi_add_todos_data( $todos ) {

    $post_ids = array();

    // Insert data
    foreach ($todos as $todo) {
        $due_date = ! empty( $todo['duedate'] ) ? $todo['duedate'] : '';
        $post_id = wp_insert_post( array( 'post_title' => $todo['itemname'], 'post_type'=>'todo', 'post_status'=>'publish' ) );
        update_post_meta( $post_id, 'is_done', 'false' );
        update_post_meta( $post_id, 'due_date', $due_date );
        $post_ids[] = $post_id;
    }

    return $post_ids;
}
```

_**DELETE Endpoint Callback:**_
```
/**
 * Callback to delete todo data.
 *
 * @since  1.0.0
 *
 * @param  object $request REST request object.
 * @return WP_REST_Response
 */
function cfwprapi_delete_todos( WP_REST_Request $request ) {

    $params = $request->get_params(); //print_r($params['id']);

    // Delete our todo data
    $response = wp_delete_post( $params['id'] );

    // If we got bad response, throw an error
    if ( ! $response ) {
        return new WP_REST_Response(
            array(
                'code'    => 'delete_failed',
                'message' => __( 'Delete failed, please try again. Id provided do not match.', 'cfwprapi' ),
                'data'    => array(
                    'response' => $response,
                ),
            ),
            500
        );
    }

    // Return post object when succeeded!
    return new WP_REST_Response(
        array(
            'code'    => 'successfully_deleted',
            'message' => sprintf( __( 'Successfully deleted.', 'cfwprapi' ) ),
            'data'    => array(
                'response' => $response,
            ),
        ),
        200
    );
}

```

_**UPDATE Endpoint Callback:**_
```
/**
 * Callback to update todo data.
 *
 * @since  1.0.0
 *
 * @param  object $request REST request object.
 * @return WP_REST_Response
 */
function cfwprapi_update_todos( WP_REST_Request $request ){

    $params = $request->get_params();

    $response = update_post_meta( $params['todo_id'], 'is_done', $params['todo_is_done'] );

    // If we got bad response, throw an error
    if ( ! $response ) {
        return new WP_REST_Response(
            array(
                'code'    => 'update_failed',
                'message' => __( 'Update failed for some reason, please try again.', 'cfwprapi' ),
                'data'    => array(
                    'response' => $response,
                ),
            ),
            500
        );
    }

    // Return post object when succeeded!
    return new WP_REST_Response(
        array(
            'code'    => 'successfully_updated',
            'message' => sprintf( __( 'Successfully updated.', 'cfwprapi' ) ),
            'data'    => array(
                'response' => $response,
            ),
        ),
        200
    );
}

```

------------------------------------

## Possible Responses:

#### **GET Endpoint Responses**

##### Authenticated with failure response:
- **Response code:** `500`
- **Response body:** `{"code":"no_data_found","message":"No todo data is found."}`

##### Authenticated, with good data:
- **Response code:** `200`
- **Response body:** `{
  "code": "fetched_all_todo_items",
  "message": "Successfully fetch all todo items.",
  "data": {
    "response": [
      {
        "ID": 88,
        "post_author": "1",
        "post_date": "2016-05-23 12:57:08",
        "post_date_gmt": "2016-05-23 12:57:08",
        "post_content": "",
        "post_title": "item3",
        "post_excerpt": "",
        "post_status": "publish",
        "comment_status": "closed",
        "ping_status": "closed",
        "post_password": "",
        "post_name": "item3",
        "to_ping": "",
        "pinged": "",
        "post_modified": "2016-05-23 12:57:08",
        "post_modified_gmt": "2016-05-23 12:57:08",
        "post_content_filtered": "",
        "post_parent": 0,
        "guid": "http://localhost/wp-rest-api/Todos/item3/",
        "menu_order": 0,
        "post_type": "todo",
        "post_mime_type": "",
        "comment_count": "0",
        "filter": "raw"
      },
      {
        "ID": 87,
        "post_author": "1",
        "post_date": "2016-05-23 12:57:08",
        "post_date_gmt": "2016-05-23 12:57:08",
        "post_content": "",
        "post_title": "item2",
        "post_excerpt": "",
        "post_status": "publish",
        "comment_status": "closed",
        "ping_status": "closed",
        "post_password": "",
        "post_name": "item2",
        "to_ping": "",
        "pinged": "",
        "post_modified": "2016-05-23 12:57:08",
        "post_modified_gmt": "2016-05-23 12:57:08",
        "post_content_filtered": "",
        "post_parent": 0,
        "guid": "http://localhost/wp-rest-api/Todos/item2/",
        "menu_order": 0,
        "post_type": "todo",
        "post_mime_type": "",
        "comment_count": "0",
        "filter": "raw"
      }
    ]
  }
}
`

#### **INSERT Endpoint Responses**

##### Unauthenticated:
- **Response code:** `403`
- **Response body:** `{"code":"rest_forbidden","message":"You don't have permission to do this.","data":{"status":403}}`

##### Authenticated, with bad data:
- **Response code:** `400`
- **Response body:** `{"code":"todo_bad_data_error","message":"Todo data is missing.","data":{"request":[]}}`

##### Authenticated with missing method:
- **Response code:** `501`
- **Response body:** `{"code":"add_todo_method_missing","message":"Adding todo data unavailable. Method may be not defined."}`

##### Authenticated with failure response:
- **Response code:** `500`
- **Response body:** `{"code":"save_failed","message":"Save failed, please try again.","data":{"response":false,"request":[]}}`

##### Authenticated, with good data:
- **Response code:** `200`
- **Response body:** `{"code":"successfully_saved","message":"Successfully inserted.","data":{"response":[80,81,82]}}` 


#### **DELETE Endpoint Responses**

##### Unauthenticated:
- **Response code:** `403`
- **Response body:** `{"code":"rest_forbidden","message":"You don't have permission to do this.","data":{"status":403}}`

##### Authenticated with failure response:
- **Response code:** `500`
- **Response body:** `{"code":"delete_failed","message":"Delete failed, please try again. Id provided do not match.","data":{"response":null}}`

##### Authenticated, with good data:
- **Response code:** `200`
- **Response body:** `{"code":"successfully_deleted","message":"Successfully deleted.","data":{"response":{"ID":74,"post_author":"1","post_date":"2016-05-23 10:49:43","post_date_gmt":"2016-05-23 10:49:43","post_content":"","post_title":"abc","post_excerpt":"","post_status":"publish","comment_status":"closed","ping_status":"closed","post_password":"","post_name":"abc-3","to_ping":"","pinged":"","post_modified":"2016-05-23 10:49:43","post_modified_gmt":"2016-05-23 10:49:43","post_content_filtered":"","post_parent":0,"guid":"http:\/\/localhost\/wp-rest-api\/Todos\/abc-3\/","menu_order":0,"post_type":"todo","post_mime_type":"","comment_count":"0","filter":"raw"}}}` 

#### **UPDATE Endpoint Responses**

##### Unauthenticated:
- **Response code:** `403`
- **Response body:** `{"code":"rest_forbidden","message":"You don't have permission to do this.","data":{"status":403}}`

##### Authenticated with failure response:
- **Response code:** `500`
- **Response body:** `{"code":"update_failed","message":"Update failed for some reason, please try again.","data":{"response":false}}`

##### Authenticated, with good data:
- **Response code:** `200`
- **Response body:** `{"code":"successfully_updated","message":"Successfully updated.","data":{"response":true}}` 


--------------------------------------

## Request:
A Get Request {{site.domain}}/wp-json/wp/v2/todo to fetch all todos from the site.
A Delete Request {{site.domain}}/wp-json/wp/v2/posts/todos/delete/{{todo.ID}} to delete a particular todo item.
A Post Request  {{site.domain}}/wp-json/wp/v2/posts/todos to add a new todo item to the site.

---------------------------------------

## Response:
Response for Get todo list
```
[
  {
    "id": 583,
    "date": "2016-05-13T13:05:43",
    "date_gmt": "2016-05-13T13:05:43",
    "guid": {
      "rendered": "http://stagingpc.com/insperity/?post_type=todo&p=583"
    },
    "modified": "2016-05-13T13:05:43",
    "modified_gmt": "2016-05-13T13:05:43",
    "slug": "br-test",
    "type": "todo",
    "link": "http://stagingpc.com/insperity/?post_type=todo&p=583",
    "title": {
      "rendered": "BR test"
    },
    "content": {
      "rendered": ""
    },
    "is_done": "true",
    "_links": {
      "self": [
        {
          "href": "http://stagingpc.com/insperity/wp-json/wp/v2/todo/583"
        }
      ],
      "collection": [
        {
          "href": "http://stagingpc.com/insperity/wp-json/wp/v2/todo"
        }
      ],
      "about": [
        {
          "href": "http://stagingpc.com/insperity/wp-json/wp/v2/types/todo"
        }
      ],
      "wp:attachment": [
        {
          "href": "http://stagingpc.com/insperity/wp-json/wp/v2/media?parent=583"
        }
      ],
      "curies": [
        {
          "name": "wp",
          "href": "https://api.w.org/{rel}",
          "templated": true
        }
      ]
    }
  },
  {
    "id": 582,
    "date": "2016-05-13T12:23:33",
    "date_gmt": "2016-05-13T12:23:33",
    "guid": {
      "rendered": "http://stagingpc.com/insperity/?post_type=todo&p=582"
    },
    "modified": "2016-05-13T12:23:33",
    "modified_gmt": "2016-05-13T12:23:33",
    "slug": "todo-1",
    "type": "todo",
    "link": "http://stagingpc.com/insperity/?post_type=todo&p=582",
    "title": {
      "rendered": "Todo 1"
    },
    "content": {
      "rendered": ""
    },
    "is_done": "false",
    "_links": {
      "self": [
        {
          "href": "http://stagingpc.com/insperity/wp-json/wp/v2/todo/582"
        }
      ],
      "collection": [
        {
          "href": "http://stagingpc.com/insperity/wp-json/wp/v2/todo"
        }
      ],
      "about": [
        {
          "href": "http://stagingpc.com/insperity/wp-json/wp/v2/types/todo"
        }
      ],
      "wp:attachment": [
        {
          "href": "http://stagingpc.com/insperity/wp-json/wp/v2/media?parent=582"
        }
      ],
      "curies": [
        {
          "name": "wp",
          "href": "https://api.w.org/{rel}",
          "templated": true
        }
      ]
    }
  }
]
```

Response for DELETE todo Item:
```
{
  "ID": 583,
  "post_author": "0",
  "post_date": "2016-05-13 13:05:43",
  "post_date_gmt": "2016-05-13 13:05:43",
  "post_content": "",
  "post_title": "BR test",
  "post_excerpt": "",
  "post_status": "publish",
  "comment_status": "closed",
  "ping_status": "closed",
  "post_password": "",
  "post_name": "br-test",
  "to_ping": "",
  "pinged": "",
  "post_modified": "2016-05-13 13:05:43",
  "post_modified_gmt": "2016-05-13 13:05:43",
  "post_content_filtered": "",
  "post_parent": 0,
  "guid": "http://stagingpc.com/insperity/?post_type=todo&p=583",
  "menu_order": 0,
  "post_type": "todo",
  "post_mime_type": "",
  "comment_count": "0",
  "filter": "raw"
}
```

Response for POST new todo item:
```
{
	"todos":
	[
		{
			"itemname":"dsfdf",
			"duedate":"12-06-15"
		}
	]
}
```
