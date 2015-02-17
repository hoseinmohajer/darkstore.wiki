```code
while(true) {
	if( idis.indexOf(k) == -1 ){
		_dashboardInfo[ i ].widgets[j].ID = k;
		idis.push(k);
		break;
	}
	k++;
}

while(idis.indexOf(k) !== -1) {
	_dashboardInfo[ i ].widgets[j].ID = k;
	idis.push(k);
	k++;
}

```