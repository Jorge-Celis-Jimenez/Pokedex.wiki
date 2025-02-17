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

# 2 approaches for DI
**1. viewModels()**
* property delegate from the androidx.activity.viewmodels or androidx.fragment.app library.
* automatically creates or retrieves a ViewModel instance that's scoped to the Activity or Fragment
* The ViewModel is created using a default ViewModelProvider.Factory if the ViewModel has no dependencies or only depends on SavedStateHandle.
* If the ViewModel has dependencies other than SavedStateHandle, you'll need to create a custom ViewModelProvider.Factory.