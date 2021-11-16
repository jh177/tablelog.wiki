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
* `/my/profile`
  * `UpcomingReservationList`
    * `UpcomingReservationItem`
  * `PastReservationList`
    * `PastReservationItem`
      * `ReviewItem`
* `/my/favorites`
  * `FavRestaurantList`
    * `FavRestaurantItem`
* `/feedback/:reservationId`
  * `ReviewForm`