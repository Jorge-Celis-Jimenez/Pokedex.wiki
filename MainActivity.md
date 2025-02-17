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
 ## 1. Androidx.activity.viewmodels using viewModels()
 ### Mechanism
___
* property delegate from the androidx.activity.viewmodels or androidx.fragment.app library.
* automatically creates or retrieves a ViewModel instance that's scoped to the Activity or Fragment
* The ViewModel is created using a default ViewModelProvider.Factory if the ViewModel has no dependencies or only depends on SavedStateHandle.
* If the ViewModel has dependencies other than SavedStateHandle, you'll need to create a custom ViewModelProvider.Factory.
 ### Pros
* Simplicity
* No need for a factory (for view models with no dependencies)
* Lifecycle Awareness: The ViewModel instance is automatically scoped to the Activity or Fragment lifecycle.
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
___
___
 ## 2. Hilt
 ### Mechanism
___
1. You annotate your ViewModel class with @HiltViewModel.
2. You use the @Inject annotation in the ViewModel's constructor to have Hilt inject its dependencies.
3. In your Activity or Fragment, you use the hiltViewModel() delegate to get the ViewModel instance.
4. Hilt automatically generates the necessary ViewModelProvider.Factory and handles the dependency injection.

 ### Pros
* **Automatic Dependency Management**: Hilt handles the creation and injection of dependencies for you. You don't need to write any factory code.
* Reduced Boilerplate: It significantly reduces the amount of boilerplate code compared to manual factory creation.
* Testability: It makes your ViewModels much easier to test because you can easily mock or provide test dependencies.
* Scalability: It scales well as your project grows and your ViewModels have more dependencies.
* Ideal for sharing: It is ideal for sharing a ViewModel between different views.
___
### Cons
* Learning Curve: There's a slight learning curve to understand how Hilt works.
* Dependency: You need to add the Hilt library to your project.
* Overhead: There is some overhead associated with using Hilt.
___
### When to use

* When your ViewModel has dependencies.
* In most medium to large-sized projects.
* When you want to write testable code.
* When you want to reduce boilerplate.
* When you want to share a ViewModel between different views.

### In summary

* Hilt ViewModel Injection is generally the better approach, especially for projects of any significant size or complexity. It provides automatic dependency management, reduces boilerplate, and improves testability.
* by viewModels() without dependencies is suitable for very simple ViewModels in small projects. If your ViewModel has dependencies, you should almost always use Hilt.
* Hilt is ideal for sharing: If you want to share a ViewModel between different views, Hilt is the best approach.

**The search results confirm that Hilt is the preferred approach for managing ViewModel dependencies. While by viewModels() is convenient for simple cases, Hilt's automatic dependency injection, reduced boilerplate, and improved testability make it the superior choice in most real-world Android projects. Recommendation Unless you have a very specific reason not to, use Hilt ViewModel Injection for your ViewModels. It's the modern, recommended, and more scalable approach.**