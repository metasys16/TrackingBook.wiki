<Grid Background="White" HorizontalAlignment="Right" VerticalAlignment="Top"  >
                        <!-- overlay with hint text -->
                        <TextBlock Margin="5,2" MinWidth="50" Text="Titre du Livre" Foreground="LightSteelBlue">
                            <TextBlock.Visibility>
                                <MultiBinding Converter="{StaticResource TextInputToVisibilityConverter}">
                                    <Binding ElementName="titre" Path="Text.IsEmpty" />
                                    <Binding ElementName="titre" Path="IsFocused" />
                                </MultiBinding>
                            </TextBlock.Visibility>
                        </TextBlock>
                        <!-- enter term here -->
                        <TextBox MinWidth="50" x:Name="titre" Height="27" Width="306" Background="Transparent" VerticalAlignment="Bottom" />
</Grid>