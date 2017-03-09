## Emerson Notes
//Add image binding documentation (how I got it to work)


Adding icons/images to project:
(Have only tested with pngs)
-Right click image folder of choice (SVG Source Files)  
-Add -> Existing Item  
-Click on added image in folder  
-In properties window  
                -Change <Build Action> to <Content>  
                -Change <Copy to Output Directory> to <Copy Always>  


Binding icons/images to keyboard grid:  
-In keyboard of choice (Alpha.xaml for top layer)  
                -Example in KEYBOARD KEYS section  
                         <controls:Key Grid.Row="2" Grid.Column="3" Grid.ColumnSpan="2"  
                                       IconImage="{StaticResource HappyIcon}"  
                                       Text="Happy"  
                                       SharedSizeGroup="KeyWithSymbol"  
                                       Value="Happy"/>  


Creating new keyboard:  
-Open Blend  
-Open KeyboardTemplate.xaml  
-Copy all content  
-Right click the folder that will contain new keyboard (View/Keyboards)  
-Add -> UserControl  
-Remove all code from newly created xaml file  
-Replace with code copied from KeyboardTemplate.xaml  
-<controls:KeyboardView x:Class="OptiKey.UI.Views.Keyboards.Common.KeyboardTemplate" <-alter KeyboardTemplate to   whatever you named your new xaml file  
-Save then exit blend  
-In Visual Studio open /UI/Controls/KeyboardHost  
-In Enums/FunctionKeys.cs add "[keyboardname]Keyboard" to list  
-In Models/KeyValues add: public static readonly KeyValue [keyboardname]KeybaordKey = new KeyValue(FunctionKeys.[keyboardname]Keyboard);  
-in UI/ViewModels/Keyboards add new class "[keyboardname].cs"  
-replicate the other keyboard files in this folder  
//Adjust food.xaml and food.xaml.cs classes to be like the others  
-In UI/Controls/KeyboardHost.cs add else if(Keyboard is ViewModelKeyboards.[keyboardname])  
                                         {  
                                               newContent = new CommonViews.[keyboardname] { DataContext = Keyboard };  
                                         }  
-In ViewModels/Management/MainViewModel.cs add case statement to InitialiseKeyboard method  
                    case Enums.Keyboards.[keyboardname]:  
                        Keyboard = new [keyboardname]();  
                        windowManipulationService.Restore();  
                        mainWindowManipulationService.ResizeDockToFull();  
                        break;  
-In MainViewModel.ServiceEventHandlers.cs add case statement to HandleFunctionKeySelectionResult method  
                    case FunctionKeys.[keyboardname]Keyboard:  
                        Log.Info("Changing keyboard to PhysicalKeys.");  
                        Keyboard = new [keyboardname]();  
                        break; 
 

Calling keyboard from keyboard key:  
-Open relevant keybaord (Alpha.xaml)  
                -Example in KEYBOARD KEYS section  
                    <controls:Key Grid.Row="2" Grid.Column="1" Grid.ColumnSpan="2"  
                      IconImage="{StaticResource FoodIcon}"  
                      Text="Food"  
                      SharedSizeGroup="KeyWithSymbol"  
                      Value="{x:Static models:KeyValues.FoodKeyboardKey}"/>  
There...easy....  