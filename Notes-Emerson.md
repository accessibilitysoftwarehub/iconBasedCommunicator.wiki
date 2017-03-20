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
* Open KeyboardTemplate.xaml  
* Copy all content  
* Right click the folder that will contain new keyboard (View/Keyboards)  
* Add -> UserControl  
* Remove all code from newly created xaml file  
* Replace with code copied from KeyboardTemplate.xaml  

````<controls:KeyboardView x:Class="OptiKey.UI.Views.Keyboards.Common.KeyboardTemplate" ````
       -> alter .KeyboardTemplate to   whatever you named your new xaml file  
* Save then exit blend  
* In Visual Studio open /UI/Controls/KeyboardHost  
* In Enums/FunctionKeys.cs add "[keyboardname]Keyboard" to list  
* In Models/KeyValues add: 

````public static readonly KeyValue [keyboardname]KeybaordKey = new KeyValue(FunctionKeys.[keyboardname]Keyboard);````
  
* In UI/ViewModels/Keyboards add new class "[keyboardname].cs"  
* Replicate the other keyboard files in this folder  
* Adjust [keyboardname].xaml and [keyboardname].xaml.cs classes to be like the others in their 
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

## Emerson Notes
//Add image binding documentation (how I got it to work)
//Spent some time atempting to have keyboard showing animated gifs - even more difficult than adding images
            -Images use BitmapImage however there is not datatype for Gif. You would need to make use of the             
             GifBitmapEncoder/Decoder class. This would be very time consuming. If David would like this looked into
             I can do that however it would take some time.