```html
{% extends 'base.html' %}

{% block title %}Auditorium{% endblock %}
{% block css_file %}audi.css{% endblock %}

{% block local_scripts %}
<script src="{{ STATIC_URL }}audi-history.js"></script>
{% endblock local_scripts %}


{% block content %}

<h3 style="text-align:center;text-transform: uppercase;">Auditorium booking</h3>
<br/><br/>
<div id="audi-history-main">
    <div style="width:98%;margin: 0 auto;">
        <div style="display: inline;float:left;text-transform: uppercase;">Welcome, {{ username }}</div>
        <div style="display: inline;float:right;"><a href="/accounts/logout/"><i class="icon ion-log-out"></i> LOG OUT</a>
        </div>
        <br/><br/>
    </div>
    <br/><br/><br/>
    <div id="audi-history-table" style="text-align: center;">
    <table border="1" id="booking-history-table">
        <tbody>
            <tr><th>Id</th><th>Date(s) and time</th><th>Time of booking</th><th>Purpose</th><th>Status</th><th>Action</th></tr>
            {% for booking in bookings %}
            <tr>
                <td>{{ booking.id }}</td>
                <td>
                    {% for i in booking.timings %}
                        {{ i.date }} ({{ i.start_time }} to {{ i.end_time }})<br/>
                    {% endfor %}
                </td>
            <td>{{ booking.time_of_request }}</td><td>{{ booking.purpose }}</td><td>{{ booking.status }}</td>
                <td>
                    <a href="/audi/cancel/{{ booking.id }}/" id="cmdCancel-{{ booking.id }}" data-id="{{ booking.id }}">{% if booking.cancellable %}Cancel{% endif %}</a><br/>
                </td>
            </tr>
            {% endfor %}
        </tbody>
    </table>
    </div>
    <br/>
    <div style="text-align: center;">
    <a href="/audi/new/" class="button button-rounded button-flat"><i class="icon ion-compose"></i> Create New Request</a>
    </div>
</div>
{% endblock %}
```