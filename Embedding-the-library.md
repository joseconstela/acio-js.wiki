# Embed
```
<script src="/aciojs.js"></script>
<script>
  aciojs.load("JOBS_SERVER_URL");
  aciojs.start();
</script>
```

# Debugging
```
aciojs.debug(function(d) {
  if (!!d.text) {
    $('pre').append( '['+d.source.toUpperCase()+'] ' + d.text + '\n');
  }

  if(d.source === 'worker') {
    var p = $('.processor.p-' + d.data.workerId);

    var j = Jobs.findOne(d.data.jobId);

    $('.job', p)
      .html('')
      .append(
        $('<a>')
          .attr('href', '/jobs/' + d.data.jobId + '/results')
          .text(j ? j.name : '')
        );

    $('.last-result', p).text(d.data.result.data);

    var t = $('.total-results', p).text();
    $('.total-results', p).text((parseInt(t) || 0)+1);
  }

});
```