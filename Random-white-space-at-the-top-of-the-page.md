I recently came across an issue while using React Native where there was white space at the top of my screen, and I couldn't get rid of it regardless of how the components were styled.

It took me a fair amount of research before I realized what was going on:

The issue occurs when you use a ListView within a TabBarIOS view (it may exist in other situations as well). It is documented as one of the issues in the React Native GitHub, so this problem might be fixed in a later patch.

For now, you can get around this issue with this code:

`<ListView  `
  `automaticallyAdjustContentInsets={false}`
  `contentInset={{bottom:49}}`
  `/* whatever other properties your ListView has */ >`

Setting automaticallyAdjustContentInsets to false removes the spacing that React Native automatically inserts in this situation. Adding {bottom:49} for the contentInset prevents any information in the ListView from being hidden behind the TabBar.