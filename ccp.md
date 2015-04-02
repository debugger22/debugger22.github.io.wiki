```python
@login_required
def booking_history(request):
    user = request.user
    today = datetime.datetime.now().date()
    bookings = BookingRequest.objects.filter(user_id=user.username).order_by('-id')
    for i in range(len(bookings)):
        if bookings[i].is_accepted:
            setattr(bookings[i], 'status', 'Confirmed')
        else:
            setattr(bookings[i], 'status', 'Pending')
        dates = bookings[i].dates.all().order_by("-date")
        setattr(bookings[i], 'timings', dates)
        if(dates[0].date < today or bookings[i].cancelled):
            setattr(bookings[i], 'cancellable', False)
        else:
            setattr(bookings[i], 'cancellable', True)

    template_dict = {
                    'is_admin': user.is_staff,
                    'username': user.username,
                    'bookings': bookings
                }
    return render(request, 'audi_history.html', template_dict)
```