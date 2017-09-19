# Sample State

```javascript
{
  entities: {
    users: {
      1: {
        username: "kkodama",
        email: "kodamasan@gmail.com",
        name: "kenta kodama",
        img_url: "http//cdn.pixabay.com/photo/2013/12/29/03/47/hawk-234999_960_720.jpg"
      },
      2: {
        username: "bob123",
        email: "bob123@bob.com",
        name: "Aaron Wayne",
        img_url: "http//cdn.pixabay.com/photo/2013/12/29/03/47/hawk-234999_960_720.jpg"
      }
    },
    events: {
      1: {
          name: "Halloween Tea",
          address: "160 spear st.",
          time: 2017:10:30:1800,
          host_id: 4,
          city_id: 1,
          information: "This is a part for great people! Bring Tea!",
          occurred: false,
          current_user_attending: false
          },
      2:  {
          name: "Christmas Tea",
          address: "160 spear st.",
          time: 2017:10:30:1800,
          host_id: 7,
          city_id: 2,
          information: "Merry Christmas!",
          occurred: false,
          current_user_attending: false
          }

    },
    cities: {
      1: {
        id: 1,
        name: "San Francisco"
        event_ids: [1]
      },
      2: {
        id: 2,
        name: "New York",
        event_ids: [2]
      }
    }
  },
  session: {
    currentUser: {
      id: 2,
      username: "bob123",
      img_url: "https://cdn.pixabay.com/photo/2013/12/29/03/47/hawk-234999_960_720.jpg"
    }
  }
};
```
