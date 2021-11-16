# Frontend Routes and Components

* `/`
  * `Root`
* `/login`
  * `SessionForm`
* `/signup`
  * `SessionForm`
* `/restaurants`
  * `RestaurantIndex`
    * `RestaurantIndexItem`
* `/restaurants/:restaurantId`
  * `RestaurantDetail`
  * `ReservationForm`
  * `ReviewIndex`
    * `ReviewIndexItem`
* `/profile`
  * `UpcomingReservationList`
    * `UpcomingReservationItem`
  * `PastReservationList`
    * `PastReservationItem`
      * `ReviewItem`
* `/favorites`
  * `FavRestaurantList`
    * `FavRestaurantItem`
* `/feedback/:reservationId`
  * `ReviewForm`