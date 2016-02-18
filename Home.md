Welcome to the react-native-tips-tricks wiki!

## # **Tips on using Image picker for React Native:**

The picker module can be grabbed from https://github.com/marcshilling/react-native-image-picker, also follow the guide their.

Basic code as follows:
       const options = {
	      	title: "Chọn ảnh cho món ăn",
	      	cancelButtonTitle: 'Hủy',
  			takePhotoButtonTitle: 'Chụp ảnh mới...',
  			chooseFromLibraryButtonTitle: 'Chọn từ ảnh có sẵn...',
  			maxWidth: 960,
  			maxHeight: 960,
	      	quality: 0.8,
	      	noData: false,
	      	storageOptions: {
	        	skipBackup: true
	      	}
	    };

	    UIImagePickerManager.showImagePicker(options, (didCancel, response) => {

	      if (didCancel) {
	        console.log('User cancelled image picker');
	      }
	      else {
	        if (response.customButton) {
	          console.log('User tapped custom button: ', response.customButton);
	        }
	        else {
	          // You can display the image using either:
	         	const source = {uri: 'data:image/jpeg;base64,' + response.data, isStatic: true};
				this.setState({
					foodImageSource: source,
					showFoodImage: true,
					isLoading: false,
				});
	        }
	      }
	    });