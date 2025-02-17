```
@AndroidEntryPoint
class MainActivity : BindingActivity<ActivityMainBinding>(R.layout.activity_main) {

  @get:VisibleForTesting
  internal val viewModel: MainViewModel by viewModels()

  override fun onCreate(savedInstanceState: Bundle?) {
    onTransformationStartContainer()
    super.onCreate(savedInstanceState)
    binding {
      adapter = PokemonAdapter()
      vm = viewModel
    }
  }
}
```
Let's break down the code. 

___
```
@AndroidEntryPoint
```
**@AndroidEntryPoint:**
* This is a Hilt annotation which indicates that this MainActivity class is an entry point for Hilt to inject dependencies.

```
class MainActivity : BindingActivity<ActivityMainBinding>(R.layout.activity_main) {
```
* **MainActivity**: This is a standard Android Activity class.
* **BindingActivity<ActivityMainBinding>**: Custom base class that handles View Binding setup.
* **ActivityMainBinding**: This is a generated class from View Binding, which allows you to access views in your layout (activity_main.xml) in a type-safe way.
* **R.layout.activity_main**: This is the layout resource for this activity.
* Modern Practice: View Binding is a modern and recommended way to interact with views in Android. Using a custom base class to handle common setup is also a good practice for code organization.

___
```
  @get:VisibleForTesting
  internal val viewModel: MainViewModel by viewModels()
```
**@get:VisibleForTesting:**
* This annotation makes the property visible for testing purposes.

**internal**: 
* Kotlin visibility modifier, meaning the property is visible within the same module.

**by viewModels()**: 
* This is a property delegate from the **androidx.activity.viewmodels library**. It's used to get a ViewModel instance that's scoped to the Activity.

# Approaches for DI
 ## 1. viewModels()
 ### Mechanism
___
* property delegate from the androidx.activity.viewmodels or androidx.fragment.app library.
* automatically creates or retrieves a ViewModel instance that's scoped to the Activity or Fragment
* The ViewModel is created using a default ViewModelProvider.Factory if the ViewModel has no dependencies or only depends on SavedStateHandle.
* If the ViewModel has dependencies other than SavedStateHandle, you'll need to create a custom ViewModelProvider.Factory.
 ### Pros
* Simplicity
* No need for a factory
* No need for a factory
___
### Cons
* Manual Dependency Management: If your ViewModel has dependencies (e.g., a repository, a use case, etc.), you need to manually create a ViewModelProvider.Factory to provide those dependencies. This can become verbose and complex as the number of dependencies grows.
* Boilerplate: Creating custom factories can lead to boilerplate code.
* Less Testable: Manually creating dependencies can make it harder to write unit tests for your ViewModel.
* Not ideal for sharing: It is not ideal for sharing a ViewModel between different views.
___
### When to use

* When your ViewModel has no dependencies or only depends on SavedStateHandle.
* For very simple ViewModels where manual dependency management isn't a burden.
* In small projects where you don't want to introduce a dependency injection library.

