# Design

music-network class diagram for the open-ended project. The boxes are the Mongoose models. Artist, Producer, and IndustryProfessional share the User fields and each add their own.

![music-network class diagram](music-network-classes.svg)

## Counted relationships

| Kind | Relationship |
| --- | --- |
| One-to-many | A user owns many portfolio items. Each portfolio item has one owner. |
| One-to-many | An opportunity receives many applications. Each application belongs to one opportunity. |
| Many-to-many | Follow joins two users. A person can follow many people, and a person can have many followers. |
| Many-to-many | Bookmark joins a user and a track. A person can bookmark many tracks, and a track can be bookmarked by many people. |

CatalogArtist and ArtistBookmark record a saved MusicBrainz artist. They are on the diagram because those collections exist. They are not a third counted many-to-many pair.

```mermaid
classDiagram
  class User {
    string _id
    string username
    string role
    string profileVisibility
  }
  class Artist {
    string stageName
    string[] genres
    string[] instruments
    boolean seeking
  }
  class Producer {
    string studioName
    string daw
    string[] specialties
  }
  class IndustryProfessional {
    string organization
    string jobTitle
    string focusArea
  }
  class PortfolioItem {
    string title
    string roleOnTrack
    number year
  }
  class Opportunity {
    string title
    string kind
    number compensation
    string status
  }
  class Application {
    string message
    string status
  }
  class Follow {
    date createdAt
  }
  class Track {
    string itunesId
    string name
    string artistName
  }
  class Bookmark {
    date createdAt
  }
  class Review {
    string body
  }
  class Activity {
    string verb
    string summary
  }
  class CatalogArtist {
    string mbid
    string name
    string artistType
    string country
  }
  class ArtistBookmark {
    date createdAt
  }

  User <|-- Artist
  User <|-- Producer
  User <|-- IndustryProfessional
  User "1" --> "*" PortfolioItem : owns
  User "1" --> "*" Opportunity : posts
  User "1" --> "*" Review : writes
  User "1" --> "*" Activity : performs
  Opportunity "1" --> "*" Application : receives
  User "1" --> "*" Application : submits
  User "follower" --> "*" Follow
  User "followee" --> "*" Follow
  User "1" --> "*" Bookmark
  Track "1" --> "*" Bookmark
  Track "1" --> "*" Review
  User "1" --> "*" ArtistBookmark
  CatalogArtist "1" --> "*" ArtistBookmark
```
