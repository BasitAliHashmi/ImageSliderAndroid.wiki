# Welcome to the Dynamic Image Slider Control Android wiki!

Features:
* Simply initialize Image Slider Control with Array-list of Strings (Images URL).
* Change image using finger swipe.
* Clickable circle indicators to jump on desired image.
* Current position highlight using circle indicator.
* Support Android-Marshmallow and previous versions up-to Android Jelly-beans.

Image slider control is built by extending these control/libraries:
* Android Volley library for image loading
* View Pager Control

Set-up control simply by append it into existing linear-layout defined in layout file.
<pre>
    void LoadSliderControl() {
        android.support.v4.app.FragmentManager fragmentManager = getSupportFragmentManager();
        android.support.v4.app.FragmentTransaction fragmentTransaction = fragmentManager.beginTransaction();

        ///fake images URL mentioned in example please create your own list of valid images URL.
        ArrayList<String> tempList = new ArrayList<String>();
        tempList.add("https://abc.com/images/first-image.jpg");
        tempList.add("https://abc.com/images/second-image.jpg");
        tempList.add("https://abc.com/images/third-image.jpg");

        ImageSliderControl slideShowFrag = new ImageSliderControl().newInstance(tempList);
        fragmentTransaction.add(R.id.fragment_container, slideShowFrag, "SlideShowProductImages");
        fragmentTransaction.commit();
    }
</pre>

Thanks.

Enjoy my work and please mention in comments if something wont work for you.