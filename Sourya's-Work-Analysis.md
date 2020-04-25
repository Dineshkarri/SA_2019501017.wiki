**Design**: On the book page, users should be able to submit a review: consisting of a rating on a scale of 1 to 5, as well as a text component to the review where the user can write their opinion about a book. Users should not be able to submit multiple reviews for the same book.


**Implementation**: I have added a review form to the book page where users can rate and comment the book. If user writes a review it is posted into the reviews table database. So, when u open the book page the reviews which were given previously appear by taking from the reviews database. To control the users limit to only one review I have added the combination of username and isbn as a  primary key which would restrict duplicates( No multiple reviews by same person to the same book)
