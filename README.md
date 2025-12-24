# Explicação do Código (Guia de Estudo)

Este documento detalha as principais classes e arquivos do projeto `Demetrius`, explicando o papel de cada um na arquitetura MVVM.

## 1. Camada de Dados (Data Layer)

Responsável por obter os dados da API.

### `data/model/Post.kt`
Define a estrutura dos dados que recebemos da API.
```kotlin
data class Post(
    val userId: Int,
    val id: Int,
    val title: String,
    val body: String
)
```
*   **Data Class**: No Kotlin, serve apenas para guardar dados. O Retrofit usa os nomes das variáveis para mapear o JSON da resposta automaticamente.

### `data/remote/ApiService.kt`
Define os endpoints da API.
```kotlin
interface ApiService {
    @GET("posts")
    suspend fun getPosts(): List<Post>

    @GET("posts/{id}")
    suspend fun getPost(@Path("id") id: Int): Post
}
```
*   **Interface**: O Retrofit implementa essa interface automaticamente.
*   **`@GET`**: Indica que é uma requisição HTTP do tipo GET.
*   **`suspend`**: Indica que a função é assíncrona (usa Coroutines) e não bloqueia a tela enquanto carrega.

### `data/remote/RetrofitClient.kt`
Cria e configura a instância do Retrofit.
*   **Singleton (`object`)**: Garante que só exista uma instância do cliente HTTP no app inteiro, economizando recursos.
*   **GsonConverterFactory**: Converte o JSON da API em objetos Kotlin (`Post`).

### `data/repository/PostRepository.kt`
O "porteiro" dos dados.
```kotlin
class PostRepository(private val apiService: ApiService) {
    suspend fun getPosts() = apiService.getPosts()
}
```
*   **Repository Pattern**: Separa a lógica de *onde* os dados vêm (API, Banco de dados) da lógica da tela. Se amanhã quisermos salvar os posts num banco de dados local (Room), só alteramos o Repository, e a tela nem fica sabendo.

---

## 2. Camada de UI e Estado (UI & State Layer)

Responsável por exibir os dados e reagir a interações.

### `ui/state/UiState.kt`
Define os possíveis estados da tela.
```kotlin
sealed class UiState<out T> {
    object Loading : UiState<Nothing>()          // Carregando
    data class Success<T>(val data: T) : UiState<T>() // Sucesso (tem dados)
    data class Error(val message: String) : UiState<Nothing>() // Erro
}
```
*   **Sealed Class**: É como um "enum superpoderoso". Garante que o estado seja *apenas* um desses três. Isso obriga a gente a tratar todos os casos na tela (o `when` fica exaustivo).

### `ui/viewmodel/PostViewModel.kt`
O cérebro da tela de lista.
*   **`MutableStateFlow`**: Um tipo de dado observável. Quando o valor dele muda, a tela é avisada e se redesenha.
*   **`viewModelScope.launch`**: Inicia uma Coroutine que morre automaticamente se a tela for fechada, evitando vazamento de memória.
*   **Lógica**:
    1.  Define estado inicial como `Loading`.
    2.  Chama o repositório (`repository.getPosts()`).
    3.  Se der certo, muda o estado para `Success` com a lista.
    4.  Se der erro (ex: sem internet), muda para `Error`.

---

## 3. Telas (Screens - Jetpack Compose)

### `ui/screens/PostListScreen.kt`
A tela principal.
*   **`collectAsState()`**: Observa o `StateFlow` do ViewModel. Se o estado mudar, essa variável atualiza e a tela recarrega.
*   **`when (val state = uiState)`**: Decide o que desenhar com base no estado atual (Loading, Success ou Error).
*   **`LazyColumn`**: É a versão moderna do `RecyclerView`. Renderiza apenas os itens visíveis na tela, sendo muito eficiente para listas longas.

### `ui/screens/DetailsScreen.kt`
Tela de detalhes.
*   **`LaunchedEffect(postId)`**: Executa um código assim que a tela abre (ou quando o `postId` muda). Usado aqui para pedir ao ViewModel que busque o post específico.

---

## 4. Navegação

### `ui/navigation/NavGraph.kt`
O mapa do aplicativo.
*   **`NavHost`**: O container onde as telas são trocadas.
*   **`composable("rota")`**: Define uma tela e seu "endereço" (rota).
*   **Argumentos**:
    ```kotlin
    composable("details/{postId}", ...)
    ```
    Define que a rota `details` espera um parâmetro `postId`.

---

## 5. Arquivos de Configuração

### `AndroidManifest.xml`
*   **`<uses-permission android:name="android.permission.INTERNET" />`**: Permissão crucial. Sem ela, o app não acessa a rede e dá erro na hora.

### `build.gradle.kts (Module: app)`
Onde adicionamos as bibliotecas.
*   `retrofit`: Para rede.
*   `navigation-compose`: Para navegação.
*   `lifecycle-viewmodel-compose`: Para usar ViewModel com Compose.
