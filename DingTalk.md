* Setup `dingtalk hook`_
* Use this plugin by running pytest normally and use the following options to customize report:


>>> pytest-messenger[ding]:
    --ding_access_token=DING_ACCESS_TOKEN
    --ding_secret=DING_SECRET
    --ding_report_link=DING_REPORT_LINK
                        Set the report link
    --ding_timeout=DING_TIMEOUT
                        Set the report send timeout



Example
-------
    $ pytest --ding_access_token=token --ding_secret=secret


All kind of problems:

.. image:: https://raw.githubusercontent.com/pytest-dev/pytest-messenger/master/img/failed.png

Passed test:

.. image:: https://raw.githubusercontent.com/pytest-dev/pytest-messenger/master/img/success.png


----

$ pytest tests --slack_hook=https://hooks.slack.com/services/... --slack_channel=test_report_channel --slack_username="Regression testing results"  --slack_report_link=http://any_address

Passed test with link:

.. image:: https://raw.githubusercontent.com/pytest-dev/pytest-messenger/master/img/success_link.png

.. _`dingtalk hook`: https://www.alibabacloud.com/help/doc-detail/52872.htm


