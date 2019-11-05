## Situação

Em uma tela com muito conteúdo, é possível esconder uma parte dele para mostrar quando clicar em uma imagem ou uma região. Neste caso, criei um botão toggle que, ao ser clicado, mostra um fragment com o conteúdo "escondido". Usei em no projeto de teste [Show Details](https://github.com/ninalofrese/ShowDetails)

![Tela de coordinator](https://github.com/ninalofrese/ShowDetails/blob/master/tela-coordinator.png)

Os elementos cruciais no layout são esses:

```
<ToggleButton
    android:id="@+id/arrows"
    android:layout_width="24dp"
    android:layout_height="24dp"
    android:layout_marginStart="16dp"
    android:layout_marginLeft="16dp"
    android:layout_marginBottom="16dp"
    android:background="@drawable/ic_arrow_down"
    android:padding="8dp"
    android:textOff=""
    android:textOn=""
    app:layout_constraintBottom_toBottomOf="@+id/imageView2"
    app:layout_constraintStart_toEndOf="@+id/textView" />

<LinearLayout
    android:id="@+id/container"
    android:layout_width="match_parent"
    android:layout_height="wrap_content"
    android:orientation="vertical"
    app:layout_constraintEnd_toEndOf="parent"
    app:layout_constraintStart_toStartOf="parent"
    app:layout_constraintTop_toBottomOf="@+id/imageView2" />
```

Na activity, você puxa os recursos para lidar com o botão, e determina o comportamento quando há o clique no toggle button.

```
final Drawable arrowDown = getResources().getDrawable(R.drawable.ic_arrow_down);
final Drawable arrowUp = getResources().getDrawable(R.drawable.ic_arrow_up);

//comecar com falso
toggle.setChecked(false);
toggle.setBackgroundDrawable(arrowDown);
collapse(container);

replaceFragment(R.id.container, fragment);

toggle.setOnCheckedChangeListener(new CompoundButton.OnCheckedChangeListener() {
   @Override
   public void onCheckedChanged(CompoundButton compoundButton, boolean isChecked) {
       if (isChecked) {
           expand(container);
           toggle.setBackgroundDrawable(arrowUp);
       } else {
           collapse(container);
           toggle.setBackgroundDrawable(arrowDown);
       }
   }
});
```

O clique no botão chama duas animações, uma responsável por esconder o fragment, outra por expandir o fragment. [O código foi retirado do StackOverflow](https://stackoverflow.com/questions/4946295/android-expand-collapse-animation)

```
public static void expand(final View view) {
        int matchParentMeasureSpec = View.MeasureSpec.makeMeasureSpec(((View) view.getParent()).getWidth(), View.MeasureSpec.EXACTLY);
        int wrapContentMeasureSpec = View.MeasureSpec.makeMeasureSpec(0, View.MeasureSpec.UNSPECIFIED);
        view.measure(matchParentMeasureSpec, wrapContentMeasureSpec);
        final int targetHeight = view.getMeasuredHeight();

        // Older versions of android (pre API 21) cancel animations for views with a height of 0.
        view.getLayoutParams().height = 1;
        view.setVisibility(View.VISIBLE);
        Animation animation = new Animation() {
            @Override
            protected void applyTransformation(float interpolatedTime, Transformation t) {
                view.getLayoutParams().height = interpolatedTime == 1
                        ? LinearLayout.LayoutParams.WRAP_CONTENT
                        : Math.max(1, (int) (targetHeight * interpolatedTime));

                view.requestLayout();
            }

            @Override
            public boolean willChangeBounds() {
                return true;
            }
        };

        // Expansion speed of 1dp/ms
        animation.setDuration(((int) (targetHeight / view.getContext().getResources().getDisplayMetrics().density)) * 4);
        view.startAnimation(animation);
    }

    public static void collapse(final View view) {
        final int initialHeight = view.getMeasuredHeight();

        Animation animation = new Animation() {
            @Override
            protected void applyTransformation(float interpolatedTime, Transformation t) {
                if (interpolatedTime == 1) {
                    view.setVisibility(View.GONE);
                } else {
                    view.getLayoutParams().height = initialHeight - (int) (initialHeight * interpolatedTime);
                    view.requestLayout();
                }
            }

            @Override
            public boolean willChangeBounds() {
                return true;
            }
        };

        // Collapse speed of 1dp/ms
        animation.setDuration(((int) (initialHeight / view.getContext().getResources().getDisplayMetrics().density)) * 4);
        view.startAnimation(animation);
    }
```