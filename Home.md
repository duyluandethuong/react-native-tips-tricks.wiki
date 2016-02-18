Welcome to the react-native-tips-tricks wiki!

## # **Tips on using Image picker for React Native:**

The picker module can be grabbed from https://github.com/marcshilling/react-native-image-picker, also follow the guide their.

After you can display the image, now it's time to get the image Base64 string to upload it to server.

The main thing here is that we must use encodeURIComponent() to encode the string before sending to server. So, our code will now looks like this:

`fetchBody = fetchBody + "CurrentUserID=" + this.state.currentUserID;`
		`fetchBody = fetchBody + "&TenMon=" + this.state.newFoodName;`
		`fetchBody = fetchBody + "&MoTa=" + this.state.newFoodDescription;`
		`fetchBody = fetchBody + "&LoaiMonAn=" + "2";`
		`fetchBody = fetchBody + "&foodImageString=" + encodeURIComponent(this.state.foodImageSource.uri); `