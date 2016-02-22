1. Code to create new textbox and add it to the render function

           var newIngredientRow = (<View key={newIngredientKey} style={lugagistyle.col}>
									<TextInput
									    style={[lugagistyle.formInput, lugagistyle.col8]}
									    value={this.state.searchString}
									    onChange={this.setTextInputSelftValue.bind(this, newTextIngredientKey)}
									    key={newTextIngredientKey}
									    placeholder='Nhập tên nguyên liệu vào đây'/>
									{deleteIngredientButton}
									<View style={lugagistyle.separator}/>
								</View>);

		//Add the new ingredient to the global array
		totalIngredientRow.push(newIngredientRow);
		
		//Set state to render it
		this.setState({ 
			ingredientListUI: totalIngredientRow 
		});

From this code, you can see that I have a TextInput component, and its onChange event is this.setTextInputSelftValue.bind(this, newTextIngredientKey)