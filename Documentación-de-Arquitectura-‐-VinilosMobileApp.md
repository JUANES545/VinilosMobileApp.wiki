
Este documento describe el diseño arquitectónico de la aplicación **VinilosMobileApp** siguiendo el patrón **MVVM (Model-View-ViewModel)**, hasta lo que tenemos trabajado en el progreso de el **Sprint 1**.  A continuación se presentan los diagramas de paquetes, clases y componentes, así como una breve descripción de cada uno.

---

## Diagrama de Paquetes

```mermaid
graph TD
    A[vinilosmobileapp] --> B[ui]
    A --> C[model]
    A --> D[repository]
    A --> E[datasource]
    A --> F[utils]

    B --> B1[home]
    B --> B2[album]
    B --> B3[artist]
    B --> B4[favorites]
    B --> B5[profile]

    E --> E1[local]
    E --> E2[remote]
```

---

## Diagrama de Clases - HomeFragment (MVVM)

```mermaid
classDiagram
    class HomeFragment {
        -binding: FragmentHomeBinding
        +onViewCreated()
        +onDestroyView()
    }

    class HomeViewModel {
        +albums: LiveData<List<Album>>
        +loadAlbums(): void
    }

    class AlbumAdapter {
        -albumList: List<Album>
        +onBindViewHolder()
        +setData()
    }

    class Album {
        +id: Int
        +name: String
        +artist: String
        +imageUrl: String
    }

    class AlbumProvider {
        +getAlbums(): List<Album>
    }

    HomeFragment --> HomeViewModel
    HomeFragment --> AlbumAdapter
    HomeViewModel --> AlbumProvider
    AlbumAdapter --> Album
```

---

## Diagrama de Clases - CreateAlbumFragment (MVVM)

```mermaid
classDiagram
    class CreateAlbumFragment {
        -binding: FragmentCreateAlbumBinding
        +onViewCreated()
        +onDestroyView()
    }

    class CreateAlbumViewModel {
        +createAlbum(album: Album): void
        +genres: LiveData<List<String>>
        +artists: LiveData<List<String>>
    }

    class Album {
        +name: String
        +year: Int
        +genre: String
        +artist: String
        +imageUrl: String
    }

    CreateAlbumFragment --> CreateAlbumViewModel
    CreateAlbumViewModel --> Album
```

---

## Diagrama de Clases - DetailAlbumFragment (MVVM)

```mermaid
classDiagram
    class DetailAlbumFragment {
        -binding: FragmentDetailAlbumBinding
        +onViewCreated()
        +onDestroyView()
    }

    class DetailAlbumViewModel {
        +getAlbumById(id: Int): LiveData<Album>
    }

    class Album {
        +id: Int
        +name: String
        +artist: String
        +imageUrl: String
        +description: String
        +songs: List<String>
        +comments: List<Comment>
    }

    class Comment {
        +author: String
        +message: String
        +timestamp: String
    }

    DetailAlbumFragment --> DetailAlbumViewModel
    DetailAlbumViewModel --> Album
    Album --> Comment
```

---

## Diagrama de Componentes

```mermaid
graph TD
    UI[User Interface Fragments]
    VM[ViewModel Layer]
    REPO[Repository Layer]
    REMOTE[Remote Data Source API]
    LOCAL[Local Data Source Provider]

    UI --> VM
    VM --> REPO
    REPO --> REMOTE
    REPO --> LOCAL
```

---

## Conclusión

Este diseño modular y desacoplado basado en MVVM facilita la escalabilidad, el mantenimiento y las pruebas. Cada fragmento tiene su ViewModel correspondiente, y la fuente de datos está desacoplada de la lógica de presentación, como se solicito en clase, no estan todas las clases y componentes porque es lo que llevamos hasta ahora según lo acordado para el Sprint 1