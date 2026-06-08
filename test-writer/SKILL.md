---
name: test-writer
description: >
  Writes unit tests, integration tests, and UI tests for Android Kotlin
  projects. Trigger this skill whenever the user asks to "write tests",
  "add test coverage", "test this ViewModel", "write an instrumented test",
  "mock this dependency", or "help me with Espresso / Compose UI testing".
  Also trigger when the user shares a class with no test file, when a bug fix
  is made (regression test needed), or when a new UseCase / Repository /
  ViewModel is created. Proactively suggest test cases when the user shares
  complex business logic, coroutine chains, or Room queries. Don't wait to be
  asked — if code is testable and untested, offer to write tests.
---

# Test Writer — Android / Kotlin

## Test Taxonomy

| Layer | Framework | Location |
|---|---|---|
| Pure Kotlin (UseCases, models, utils) | JUnit 5 + MockK | `src/test/` |
| ViewModel (coroutines + StateFlow) | JUnit 4/5 + Turbine + MockK | `src/test/` |
| Room Database | JUnit 4 + Room in-memory | `src/androidTest/` |
| Repository (network) | JUnit 5 + MockWebServer + MockK | `src/test/` |
| Compose UI | Compose Testing + Espresso | `src/androidTest/` |
| End-to-End / User journey | Espresso + UIAutomator | `src/androidTest/` |

## ViewModel Test Template
```kotlin
@OptIn(ExperimentalCoroutinesApi::class)
class MyViewModelTest {

    @get:Rule
    val mainDispatcherRule = MainDispatcherRule() // sets Main to UnconfinedTestDispatcher

    private val myRepository: MyRepository = mockk()
    private lateinit var viewModel: MyViewModel

    @Before
    fun setUp() {
        viewModel = MyViewModel(myRepository)
    }

    @Test
    fun `given valid input, uiState emits Success`() = runTest {
        // Arrange
        coEvery { myRepository.fetchData() } returns Result.success(fakeData)

        // Act + Assert with Turbine
        viewModel.uiState.test {
            viewModel.loadData()
            assertEquals(UiState.Loading, awaitItem())
            assertEquals(UiState.Success(fakeData), awaitItem())
            cancelAndIgnoreRemainingEvents()
        }
    }
}
```

## UseCase / Repository Test Patterns
- Use `MockK` for dependencies; prefer `coEvery` / `coVerify` for suspend fns.
- Use `MockWebServer` (OkHttp) for Retrofit; enqueue `MockResponse` objects.
- Use `Room.inMemoryDatabaseBuilder()` for DAO tests — no mocking needed.

## Compose UI Test Template
```kotlin
@get:Rule
val composeRule = createAndroidComposeRule<MainActivity>()

@Test
fun loginButton_isEnabled_whenFieldsFilled() {
    composeRule.onNodeWithTag("emailField").performTextInput("user@test.com")
    composeRule.onNodeWithTag("passwordField").performTextInput("password123")
    composeRule.onNodeWithTag("loginButton").assertIsEnabled()
}
```

## Test Quality Rules
- **Arrange / Act / Assert** structure always.
- Test names: backtick strings describing behaviour → `given X, when Y, then Z`.
- One assertion concept per test (multiple `assert` calls on the same object OK).
- Never use `Thread.sleep()` — use `TestCoroutineDispatcher` / `advanceTimeBy()`.
- Test edge cases: empty list, null, network error, empty DB, rapid user input.

## Output Format
1. Import block (complete, correct)
2. Test class with `@Before` setup
3. Test functions (min 3: happy path, error path, edge case)
4. Brief comment explaining *what* each test validates and *why* it matters
