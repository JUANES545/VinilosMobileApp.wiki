Este documento describe el diseño arquitectónico de la aplicación **VinilosMobileApp** siguiendo el patrón **MVVM (Model-View-ViewModel)**, hasta lo que tenemos trabajado en el **Sprint 1**. A continuación se presentan los diagramas de paquetes, clases y componentes, así como una breve descripción de cada uno.

---

## Diagrama de paquetes

```mermaid
graph TD
    A[com.example.vinilosmobileapp] --> B[ui]
    A --> C[model]
    A --> D[repository]
    A --> E[datasource]
    A --> F[utils]
    A --> G[App.kt]
    A --> H[MainActivity.kt]

    B --> B1[home]
    B --> B2[album]
    B --> B3[artist]
    B --> B4[profile]

    C --> C1[dto]
    D --> D1[AlbumRepository.kt]
    D --> D2[ArtistRepository.kt]
    E --> E1[local]
    E --> E2[remote]
    F --> F1[DialogHelper.kt]
    F --> F2[ErrorHandler.kt]
    F --> F3[FavoritesManager.kt]
    F --> F4[randomDataProvider.kt]
```

---

## Diagrama de clases – HomeModule (MVVM)

```mermaid
classDiagram
    class HomeFragment {
        - binding: FragmentHomeBinding
        + onViewCreated()
        + onDestroyView()
    }
    class HomeViewModel {
        + albums: LiveData<List<Album>>
        + loadAlbums(): void
    }
    class AlbumAdapter {
        - albumList: List<Album>
        + onBindViewHolder()
        + setData(list: List<Album>)
    }
    class AlbumRepository {
        + getAlbums(): LiveData<List<Album>>
    }
    class Album {
        + id: Int
        + name: String
        + artist: String
        + imageUrl: String
    }

    HomeFragment --> HomeViewModel
    HomeViewModel --> AlbumRepository
    HomeFragment --> AlbumAdapter
    AlbumAdapter --> Album
```

---

## Diagrama de clases – AlbumModule (MVVM)

```mermaid
classDiagram
    class CreateAlbumFragment {
        - binding: FragmentCreateAlbumBinding
        + onViewCreated()
        + onDestroyView()
    }
    class CreateAlbumViewModel {
        + createAlbum(album: Album): LiveData<Result>
        + genres: LiveData<List<String>>
        + artists: LiveData<List<String>>
    }
    class DetailAlbumFragment {
        - binding: FragmentDetailAlbumBinding
        + onViewCreated()
        + onDestroyView()
    }
    class DetailAlbumViewModel {
        + getAlbumById(id: Int): LiveData<Album>
    }
    class Album {
        + id: Int
        + name: String
        + year: Int
        + genre: String
        + artist: String
        + imageUrl: String
        + description: String
        + songs: List<String>
        + comments: List<Comment>
    }
    class Comment {
        + author: String
        + message: String
        + timestamp: String
    }

    CreateAlbumFragment --> CreateAlbumViewModel
    CreateAlbumViewModel --> AlbumRepository
    DetailAlbumFragment --> DetailAlbumViewModel
    DetailAlbumViewModel --> AlbumRepository
    Album --> Comment
```

---

## Diagrama de clases – ArtistModule (MVVM)

```mermaid
classDiagram
    class ArtistFragment {
        - binding: FragmentArtistBinding
        + onViewCreated()
        + onDestroyView()
    }
    class ArtistViewModel {
        + artists: LiveData<List<Artist>>
        + loadArtists(): void
    }
    class CreateArtistFragment {
        - binding: FragmentCreateArtistBinding
        + onViewCreated()
        + onDestroyView()
    }
    class CreateArtistViewModel {
        + createArtist(artist: Artist): LiveData<Result>
    }
    class DetailArtistFragment {
        - binding: FragmentDetailArtistBinding
        + onViewCreated()
        + onDestroyView()
    }
    class DetailArtistViewModel {
        + getArtistById(id: Int): LiveData<ArtistDetail>
    }
    class Artist {
        + id: Int
        + name: String
        + birthDate: String
        + description: String
        + imageUrl: String
    }
    class ArtistDetail {
        + albums: List<Album>
        + comments: List<Comment>
    }

    ArtistFragment --> ArtistViewModel
    CreateArtistFragment --> CreateArtistViewModel
    DetailArtistFragment --> DetailArtistViewModel
    ArtistViewModel --> ArtistRepository
    CreateArtistViewModel --> ArtistRepository
    DetailArtistViewModel --> ArtistRepository
```

---

## Diagrama de componentes

```mermaid
graph TD
    UI[UI: Fragments] --> VM[ViewModel Layer]
    VM --> REPO[Repository Layer]
    REPO --> REMOTE[Remote Data Source]
    REPO --> LOCAL[Local Data Source]
    F[Utils Layer] --> VM
```

---

## Conclusión

Este diseño, basado en los patrones **MVVM**, **Repository** y **Service Adapter**, mantiene cada capa desacoplada, facilita el testing y permite escalar nuevas funcionalidades conforme avancemos en los próximos sprints.
