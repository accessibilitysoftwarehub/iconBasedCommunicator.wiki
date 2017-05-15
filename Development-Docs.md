## Resizing icons/images for project:
 *  Open Adobe Photoshop
 *  If Actions Window is not open, press Alt+F9 to do so
 *  Click the Menu Icon on the Action Window and select Load Actions...
 *  Navigate to project repository on your local computer and open iconBasedCommunicator->PhotoshopActions and load Icon.atn
 *  Select File->Automate->Batch...
 *  Under Source: Folder, click choose... and select the folder of images you wish to resize
 *  Leave Include All Subfolders unchecked
 *  Ensure Override Action "Save As" Commands is ticked
 *  Click OK to start resizing

## Adding icons/images to project:
(Have only tested with pngs)
 *  Right click image folder of choice (SVG Source Files)  
 *  Add -> Existing Item  
 *  Click on added image in folder  
 *  In properties window  
                -> Change [Build Action] to [Content]  
                -> Change [Copy to Output Directory] to [Copy Always] 
 
## Binding icons/images to keyboard grid:  
* Add key to Resources/Icons/KeySymbols.xaml  
                ->Example  

         <BitmapImage x:Key="HappyIcon" UriSource="/Resources/Icons/SVG Source Files/happy.png"/>  
* In keyboard of choice (Alpha.xaml for top layer)  
                ->Example in KEYBOARD KEYS section  

         <controls:Key Grid.Row="2" Grid.Column="3" Grid.ColumnSpan="2"  
                       IconImage="{StaticResource HappyIcon}"  
                       Text="Happy"  ````
                       SharedSizeGroup="KeyWithSymbol"
                       Value="Happy"/> 


## Creating new keyboard:  
* Open Blend  
* Open IconKeyboardTemplate.xaml  
* Copy all content  
* Right click the folder that will contain new keyboard (View/Keyboards)  
* Add -> UserControl  
* Remove all code from newly created xaml file  
* Replace with code copied from KeyboardTemplate.xaml  

````<controls:KeyboardView x:Class="OptiKey.UI.Views.Keyboards.Common.KeyboardTemplate" ````
       -> alter .KeyboardTemplate to   whatever you named your new xaml file  
* Save then exit blend  
* In Visual Studio open /UI/Controls/KeyboardHost  ---UnClear, Why?---  
* In Enums/FunctionKeys.cs add "[keyboardname]Keyboard" to list  
* In Enums/Keyboards.cs add "[keyboardname]Keyboard" to list  
* In Models/KeyValues add: 

````public static readonly KeyValue [keyboardname]KeybaordKey = new KeyValue(FunctionKeys.[keyboardname]Keyboard);````
  
* In UI/ViewModels/Keyboards/Common add new class "[keyboardname].cs"  
* Replicate the other keyboard files in this folder making sure the correct import is used, Keyboard is inherited and the class is public  
* Adjust [keyboardname].xaml so the x:Class="OptiKey.UI.Views.Keyboards.Common.TestKeyboard" path is correct "At top of file"
* Adjust [keyboardname].xaml.cs so that the import is correct, the class is public and it inherits KeyboardView correctly.
* In UI/Controls/KeyboardHost.cs add:

          else if(Keyboard is ViewModelKeyboards.[keyboardname])  
               {  
                   newContent = new CommonViews.[keyboardname] { DataContext = Keyboard };  
               }  

* In ViewModels/Management/MainViewModel.cs add case statement to InitialiseKeyboard method:
  
          case Enums.Keyboards.[keyboardname]:  
                Keyboard = new [keyboardname]();  
                windowManipulationService.Restore();  
                mainWindowManipulationService.ResizeDockToFull();  
                break;
  
* In MainViewModel.ServiceEventHandlers.cs add case statement to HandleFunctionKeySelectionResult method:
  
          case FunctionKeys.[keyboardname]Keyboard:  
               Log.Info("Changing keyboard to PhysicalKeys.");  
               Keyboard = new [keyboardname]();  
               break;
 
## Calling keyboard from keyboard key:  
* Open relevant keybaord (Alpha.xaml)  
                ->Example in KEYBOARD KEYS section  

           <controls:Key Grid.Row="2" Grid.Column="1" Grid.ColumnSpan="2"  
                         IconImage="{StaticResource FoodIcon}"  
                         Text="Food"  
                         SharedSizeGroup="KeyWithSymbol"  
                         Value="{x:Static models:KeyValues.FoodKeyboardKey}"/> 
 
There...easy....  


## Image Binding:
* Add this new key path property to the key class. (key.cs)

            public static readonly DependencyProperty IconImageProperty =
            DependencyProperty.Register("IconImage", typeof(BitmapImage), typeof(Key),
            new PropertyMetadata(default(string), OnIconImageOrTextChanged));
 
            public BitmapImage IconImage
            {
                get { return (BitmapImage)GetValue(IconImageProperty); }
                set { SetValue(IconImageProperty, value); }
            }

            private static void OnIconImageOrTextChanged(DependencyObject sender, DependencyPropertyChangedEventArgs      e)
            {
                var senderAsKey = sender as Key;
                if (senderAsKey != null && senderAsKey.PropertyChanged != null)
                {
                    senderAsKey.OnPropertyChanged("HasImage");
                    senderAsKey.OnPropertyChanged("HasText");
                }
            }

            public bool HasImage { get { return IconImage != null; } }

* Modify the theme so the key template includes an image bound to a new image path property on the key class. (Android_Dark.xaml)

            <!-- This is the template for an individual Key. The actual components are down at the bottom, you'll see   Text and Path already.
            we need to add an Image -->           
            <Style TargetType="{x:Type controls:Key}">
                <Setter Property="Template">
                                    ...

             <TextBlock Style="{StaticResource KeyTextStyle}" />
             <Path Style="{StaticResource KeySymbolStyle}" Width="64" Height="64" VerticalAlignment="Center" />
<!-- add image to template-->             <Image Style="{StaticResource KeyImageStyle}" />

             <Style x:Key ="KeyImageStyle" TargetType="Image">
                <Setter Property="Source" Value="{Binding Path=IconImage, RelativeSource={RelativeSource AncestorType={x:Type controls:Key}}, Mode=OneWay}"/>
 
                <Style.Triggers>
                   
                    <!--Is there an IconImage to display-->
                    <!-- If this key instance's HasImage property = true (see Key.cs for event handlers -->
                    <!-- then this element is visible. If HasImage is false, it's not. This sort of beats up -->
                    <!-- the styling of the symbols and text, but I think that's buried in the other styles.-->
                   
                    <DataTrigger Binding="{Binding Path=HasImage, RelativeSource={RelativeSource AncestorType={x:Type controls:Key}}, Mode=OneWay}" Value="True">
                        <Setter Property="Visibility" Value="Visible" />
                    </DataTrigger>
 
                    <DataTrigger Binding="{Binding Path=HasImage, RelativeSource={RelativeSource AncestorType={x:Type controls:Key}}, Mode=OneWay}" Value="False">
                        <Setter Property="Visibility" Value="Hidden" />
                    </DataTrigger>
 
                </Style.Triggers>
 
                </Style>

## Emerson Notes
//Spent some time atempting to have keyboard showing animated gifs - even more difficult than adding images
            -Images use BitmapImage however there is not datatype for Gif. You would need to make use of the             
             GifBitmapEncoder/Decoder class. This would be very time consuming. If David would like this looked into
             I can do that however it would take some time.

//Have found a good cource of icons
            -Flaticon.com
            -Created account

//Need to create initial keyboard for icons to populate and revert english alpha keyboard back to normal (will need to add icon folder structure