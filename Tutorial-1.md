Intro:

The purpose of this tutorial is to cover some common traps when attempting to deploy .NET MAUI compiled bindings.

Setup
 - Clone the repo git@github.com:stephenquan/MauilBindingTutorial
 - Build and run the application once and observe the following warnings/errors
```
1>F:\Maui\MauiBindingTutorial\MauiBindingTutorial\MainPage.xaml(9,49): XamlC warning XC0022: Binding could be compiled to improve runtime performance if x:DataType is specified. See https://learn.microsoft.com/dotnet/maui/fundamentals/data-binding/compiled-bindings for more information.
1>F:\Maui\MauiBindingTutorial\MauiBindingTutorial\MainPage.xaml(12,28): XamlC warning XC0022: Binding could be compiled to improve runtime performance if x:DataType is specified. See https://learn.microsoft.com/dotnet/maui/fundamentals/data-binding/compiled-bindings for more information.
1>F:\Maui\MauiBindingTutorial\MauiBindingTutorial\MainPage.xaml(17,16): XamlC warning XC0025: Binding was not compiled because it has an explicitly set Source property and compilation of bindings with Source is not enabled. Consider enabling this optimization by setting the <MauiEnableXamlCBindingWithSourceCompilation>true</MauiEnableXamlCBindingWithSourceCompilation> in your project file and make sure the correct x:DataType is specified for this binding. See https://learn.microsoft.com/dotnet/maui/fundamentals/data-binding/compiled-bindings for more information.
```

Tutorial questions:

<details>
<summary><b>Q 1: What's wrong with the MainPage constructor?</summary>

BindingContext is set after InitializeComponent(), momentarily causing bindings to see an uninitialized BindingContext. To resolve it, either:
 - move the BindingContext initialization to before the InitializeComponent, or
 - set BindingContext in XAML.

The other issue is that BindingContext set at the root level with compiled bindings cannot be changed
 - Consider making the class sealed
 - Else consider setting BindingContext at a non root level

</details>

<details>
<summary><b>Q 2: How to enable compiled-bindings in MainPage.xaml?</summary>

Set x:DataType 3 times: (1) x:DataType="local:MainPage", (2) x:DataType="x:Int32", and (3) x:DataType=Entry

```xaml
<?xml version="1.0" encoding="utf-8" ?>
<ContentPage
    x:Class="MauiBindingTutorial.MainPage"
    xmlns="http://schemas.microsoft.com/dotnet/2021/maui"
    xmlns:x="http://schemas.microsoft.com/winfx/2009/xaml"
    xmlns:local="clr-namespace:MauiBindingTutorial"
    x:Name="mainPage"
    x:DataType="local:MainPage">
    <VerticalStackLayout Padding="30" Spacing="25">
        <CollectionView x:Name="collectionView" ItemsSource="{Binding Primes}">
            <CollectionView.ItemTemplate>
                <DataTemplate x:DataType="x:Int32">
                    <Label Text="{Binding .}" />
                </DataTemplate>
            </CollectionView.ItemTemplate>
        </CollectionView>
        <Entry x:Name="entry" />
        <Label Text="{Binding Text.Length, x:DataType=Entry, Source={Reference entry}}" />
    </VerticalStackLayout>
</ContentPage>
```

</details>

<details>
<summary><b>Q 3: What is the impact of setting only one x:DataType in MainPage.xaml?</summary>

The Label in the DataTemplate will appear empty because the {Binding .} is being compiled with the wrong type. To fix, the DataTemplate needs to have a x:DataType="x:Int32" set to override the top-level x:DataType="local:MainPage".

</details>

<details>
<summary><b>Q 4: What is the other impact of settings only one x:DataType in MainPage.xaml with MauiEnableXamlCBindingWithSourceCompilation set to true in the csproj?</summary>

To problem described in question 3 will now similarly impact question 4. The Binding to Source will break the character count at the bottom of the page, resulting in a blank character count. To fix, we need to have x:DataType=Entry to override the top-level x:DataType="local:MainPage"

</details>

<details>
<summary><b>Q 5: How to move CollectionView Primes to the code-behind with .NET MAUI SetBinding?</summary>

```c#
namespace MauiBindingTutorial;
public MainPage()
{
    BindingContext = this;
    InitializeComponent();
    collectionView.SetBinding(
        CollectionView.ItemsSourceProperty,
        BindingBase.Create(static (MainPage ctx) => ctx.Primes, BindingMode.OneWay, source: this));
}
```

Notes:
 - Syntax is more complex than SetBinding(CollectionView.ItemSourceProperty, nameof(Primes), source: this)
 - BindingBase.Create is tricky to get right
   - Functional default must be declared static despite the documentation not suggesting so
   - BindingMode is not defaulted to OneWay, but it should be

</details>


<details>
<summary><b>Q 6: How to move CollectionView Primes to the code-behind with CommunityToolkit.Maui BindableObject extensions?</summary>

```c#
using CommunityToolkit.Maui.Markup;
namespace MauiBindingTutorial;
public partial class MainPage : ContentPage
{
    public List<int> Primes { get; } = new List<int>() { 2, 3, 5, 7, 11, 13, 17, 19, 23, 29 };
    public MainPage()
    {
        BindingContext = this;
        InitializeComponent();
        collectionView.Bind(
            CollectionView.ItemsSourceProperty,
            (MainPage ctx) => ctx.Primes,
            source: this);
    }
}
```

<details>
<summary><b>Q 8: How would we move the countLabel nested compiled-binding from XAML to a C#?

Either,

```c#
countLabel.
    SetBinding(Label.TextProperty,
    BindingBase.Create(
        static (Entry ctx) => ctx.Text.Length,
        BindingMode.OneWay,
        source: entry));
```

Or,

```c#
countLabel
    .Bind(
        Label.TextProperty,
        static (Entry ctx) => ctx.Text.Length,
        handlers:
        [
            (entry => entry, nameof(Entry.Text)),
            (entry => entry.Text, nameof(Entry.Text.Length))
        ],
        source: entry);
```
</details>

Notes:
 - Syntax is more complex than SetBinding(CollectionView.ItemSourceProperty, nameof(Primes), source: this)
 - BindingBase.Create is tricky to get right
   - Functional default must be declared static despite the documentation not suggesting so
   - BindingMode is not defaulted to OneWay, but it should be

</details>

<details>
<summary><b>Q 9: How would would we change the implementation from an incrementing character count to a decrementing available character count?

Either,

```c#
countLabel
    .Bind(
        Label.TextProperty,
        static (Entry ctx) => ctx.Text.Length,
        handlers:
        [
            (entry => entry, nameof(Entry.Text)),
            (entry => entry.Text, nameof(Entry.Text.Length))
        ],
        source: entry,
        convert: (int length) => 32 - length);
```

Or,

```c#
countLabel
    .Bind(
        Label.TextProperty,
        binding1: BindingBase.Create(static (Entry ctx) => ctx.Text.Length, BindingMode.OneWay, source: entry),
        binding2: BindingBase.Create(static (Entry ctx) => ctx.MaxLength, BindingMode.OneWay, source: entry),
        convert: ((int length, int maxLength) values) => values.maxLength - values.length);
```
</details>

Notes:
 - Bind has a shorter syntax than SetBinding
 - BindingMode.OneWay is the default
 - Can drop the static keyword from the function delegate
 - Can chain multiple Bind
 - Elimination of the BindingBase.Create() call

</details>

<details>
<summary><b>Q 7: What are the potential problems with setting MainPage's BindingContext, and how would we work around it?</summary>
It prevents somebody from subclassing and reusing the component.
</details>

References:
 - https://learn.microsoft.com/en-us/dotnet/maui/fundamentals/data-binding/compiled-bindings?view=net-maui-9.0