Udiddit, a social news aggregation, web content rating, and discussion website, is currently using a risky and unreliable Postgres database schema to store the forum posts, discussions, and votes made by their users about different topics.

The schema allows posts to be created by registered users on certain topics and can include a URL or a text content. It also allows registered users to cast an upvote (like) or downvote (dislike) for any forum post that has been created. In addition to this, the schema also allows registered users to add comments on posts.

Here is the DDL used to create the schema:

<img width="614" alt="Screenshot 2022-10-18 142524" src="https://user-images.githubusercontent.com/62555366/196513608-77a18a62-65e4-4812-8c4c-5cc0b0237cfb.png">
